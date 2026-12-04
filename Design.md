[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、関数とプロパティの一覧は [[機能|API]] にあります。

## 層

```
src/riff.js        バイト列  -> RIFF チャンクの木 (SoundFont を知らない)
src/hydra.js       pdta     -> 9 種類の生のレコード配列 (表駆動、検証つき)
src/generators.js  ジェネレータ・モジュレータの定義と文字列化
src/model.js       hydra    -> Preset -> Zone[] -> Instrument -> Zone[] -> Sample
src/soundfont.js   入口: parseSoundFont()、INFO、PCM (smpl + sm24)
viewer/            ブラウザの UI。src/soundfont.js だけを使う
```

- 各層は 1 つ下の層だけを読みます。`generators.js` は定義の表で、hydra と model から使います。
- `parseSoundFont()` は読み込み時に全部を 1 回で作ります (遅延評価はしません)。7.6 MB の同梱サンプルで十数 ms 以下です。
- 元の `ArrayBuffer` は `sf.buffer` に持ち続け、PCM は `getSampleData()` / `readPcm()` を呼んだときに必要な範囲だけ変換します。

## riff.js

`parseRiff(buffer)` は RIFF のチャンクを木にします。

```
{ id: 'RIFF', type: 'sfbk', offset, size, children: [
    { id: 'LIST', type: 'INFO', offset, size, children: [ { id: 'ifil', offset, size }, ... ] },
    { id: 'LIST', type: 'sdta', ... children: [ { id: 'smpl', ... }, { id: 'sm24', ... }? ] },
    { id: 'LIST', type: 'pdta', ... children: [ { id: 'phdr', ... }, ... ] },
] }
```

- `offset` は中身の先頭 (ヘッダの 8 バイトの後)、`size` は中身のバイト数です。`type` と `children` は RIFF と LIST にだけあります。
- 奇数長のチャンクの後の詰め物 (pad byte) を飛ばします。
- LIST の中は、残りが 8 バイト以上ある間サブチャンクを読みます。端数は無視します。
- `findChunk(parent, id, type)` は直下の子で最初に一致したものを返します。

## soundfont.js

`parseSoundFont(buffer)` は次の順に処理します。

1. `parseRiff()`。form type が `sfbk` でなければ `RiffError`。
2. `LIST INFO`、`LIST sdta`、`LIST pdta` を探す (順番は問わない)。どれかが無ければ `RiffError`。
3. INFO を `sf.info` にする。`ifil` と `iver` は `'2.1'` のような `major.minor` の文字列、`isng` `INAM` `irom` `ICRD` `IENG` `IPRD` `ICOP` `ICMT` `ISFT` は最初の NUL までの文字列です。ほかの ID は読みません。
4. `parseHydra()` → `buildModel()`。
5. `smpl` と `sm24` のチャンクを覚えておく (PCM は変換しない)。

## hydra.js

pdta の 9 チャンクを、`RECORD_LAYOUTS` の表に従って読み、凍結 (`Object.freeze`) したレコードの配列にします。終端のレコード (EOP / EOI / EOS) も含め、ファイルにあるまま並べます。

| チャンク | 大きさ | フィールド |
|---|---|---|
| `phdr` | 38 | `name`, `preset`, `bank`, `bagIndex`, `library`, `genre`, `morphology` |
| `pbag` / `ibag` | 4 | `genIndex`, `modIndex` |
| `pmod` / `imod` | 10 | `srcOper`, `destOper`, `amount` (符号付き), `amtSrcOper`, `transOper` |
| `pgen` / `igen` | 4 | `oper`, `rawAmount` (符号無し 16 ビット), `amount` (解釈した値) |
| `inst` | 22 | `name`, `bagIndex` |
| `shdr` | 46 | `name`, `start`, `end`, `startLoop`, `endLoop`, `sampleRate`, `originalPitch`, `pitchCorrection` (符号付き), `sampleLink`, `sampleType` |

- 名前は 20 バイトのうち最初の NUL の手前までで、末尾の空白を取ります。
- ジェネレータの `amount` は `decodeGenAmount()` で解釈します。keyRange (43) と velRange (44) は `{lo, hi}` (下位バイトが lo)、instrument (41)、sampleID (53)、sampleModes (54)、exclusiveClass (57) は符号無し、それ以外は符号付きです。
- 検証して `RiffError` にするもの:
  - 9 チャンクのどれかが無い
  - チャンクの大きさがレコードの大きさの倍数でない、またはレコードが 0 個 (終端が無い)
  - `phdr.bagIndex`、`pbag.genIndex` / `modIndex`、`inst.bagIndex`、`ibag.genIndex` / `modIndex` が減っている、または参照先の配列の範囲外

この検証により、model 層ではインデックスの範囲をそのまま信じて辿れます。

## model.js

### ゾーンの組み立て

ヘッダ (phdr / inst) の i 番目のバッグは `bagIndex[i]` から `bagIndex[i + 1]` の手前まで、バッグ b のジェネレータは `genIndex[b]` から `genIndex[b + 1]` の手前まで (モジュレータも同じ) です。

- ゾーンの `generators` はファイルの順に全部並べます (keyRange、velRange、instrument / sampleID も含む)。
- keyRange と velRange はゾーンの `keyRange` / `velRange` にも入れます。無ければ `{lo: 0, hi: 127}` です。
- 最後のジェネレータが終端のジェネレータ (プリセットでは instrument、インストゥルメントでは sampleID) なら、普通のゾーンとして `zones` に入れ、参照先のオブジェクトを `zone.instrument` / `zone.sample` に入れます。
- 終端のジェネレータが無いゾーンは、最初のゾーンならグローバルゾーン (`globalZone`、仕様 7.3 / 7.7)、2 番目以降なら警告を出して捨てます。
- 参照先が無い (範囲外の番号) ときは、`null` にして警告を出します。

### オブジェクト

- サンプルは `shdr` の最後のレコードを除いて作ります。`end` と `endLoop` は仕様どおり含まない位置 (exclusive) です。`sampleType` の right / left / linked (ROM も含む) で `sampleLink` が範囲内なら、`linkedSample` に相手のサンプルを入れます。
- インストゥルメント → プリセットの順に作り、同じオブジェクトを参照で共有します (`sf.instruments[i]` とゾーンの `instrument` は同じオブジェクト)。
- 逆向きの参照 `usedBy` (インストゥルメントを使うプリセット、サンプルを使うインストゥルメント) を重複無しで付けます。
- `sf.presets` はバンク、プログラムの順に並べ替えます。`index` は phdr の中の位置のままです。
- モジュレータは、ソースと量のソースを `decodeModSource()` で解読し、行き先の名前 (`destName`) を付けます。行き先の最上位ビットが立っていれば、別のモジュレータへのリンク (`link→mod#N`) です。

## generators.js

`GENERATORS` は仕様 8.1.2 / 8.1.3 のジェネレータ 0〜60 の表で、名前、型 (`s16` / `u16` / `range`)、単位、既定値を持ちます。`GEN` は名前から番号を引く表です (`GEN.keyRange === 43`)。

`formatGenAmount(oper, amount, relative)` は単位を換算した文字列を返します。

| 単位 | 換算 (絶対値) | 換算 (`relative = true`) |
|---|---|---|
| timecent | 2^(v/1200) 秒 (-32768 以下は 0 秒) | `+v tcent (×倍率)` |
| abscent | 8.176 × 2^(v/1200) Hz | `+v cent (×倍率)` |
| cB | v / 10 dB | `+v/10 dB` |
| permille | v / 10 % | `+v/10 %` |
| pan | 中央、または v / 10 % の L / R | `+v/10 %` |
| key / vel | ノート名と番号、範囲。負なら off | (換算しない) |
| sampleModes | no loop / loop / loop + release | (換算しない) |

プリセットのジェネレータはインストゥルメントの値に足すオフセット (仕様 8.5) なので、絶対値として換算しないよう `relative = true` で表示します。ビューアもそうしています。

## エラーと警告

- 続けられない問題は `RiffError` (`Error` のサブクラス) を投げます。メッセージに位置や ID が入ります。
- 続けられる問題は `sf.warnings` (文字列の配列) に入れます。
  - ゾーンが存在しないインストゥルメント / サンプルを参照している
  - 2 番目以降のゾーンに終端のジェネレータが無い (そのゾーンは捨てる)

# 既知の制限

- 読むだけで、.sf2 への書き出しはできない。
- 音源としての合成はしない。既定値、グローバルゾーン、プリセットのオフセットを合わせたジェネレータの実効値は計算せず、既定のモジュレータ (仕様 8.4) も足さない。
- keyRange / velRange がゾーンの先頭にあるか (仕様の決まり) は確かめない。
- INFO と名前の文字列は 1 バイトを 1 文字 (Latin-1) として読む。UTF-8 や Shift_JIS の名前は化ける。
- 各配列の最後のレコードを終端とみなし、名前 (EOP / EOI / EOS) は確かめない。
- 同じ ID の LIST やチャンクが 2 つあると、最初のものだけを使う。`findPreset()` も同じバンクとプログラムが複数あれば最初のものを返す。
- ROM サンプル (`sampleType` の 0x8000) も smpl から読む (ROM の中身は持たないので意味の無い音になる)。
- サンプルのループ位置が `start`〜`end` の外にあっても確かめない (`getSampleData()` の `loopStart` / `loopEnd` が負や範囲外になる)。
- sdta に smpl が無いファイルでは、`getSampleData()` / `readPcm()` が TypeError になる。
- sm24 は smpl のサンプル数以上の大きさがあるときだけ使う。
- ビューアの制限は [[ビューア|Viewer]] にあります。
