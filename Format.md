[[Home]] > [[SoundFont 2 形式|Format]]

# SoundFont 2 形式

SoundFont 2 (拡張子 .sf2) ファイルの中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて sf2.js で読みたい人は「レベル 3」から読んでください。
sf2.js での読み方は [[設計|Design]] と [[利用方|Usage]]、オブジェクトのキーは [[機能|API]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | SoundFont を使ったことがある人 | SoundFont とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | チャンクの見分け方と、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | pdta の 9 つの表のレコード、プリセットからサンプルまでのたどり方、ジェネレータ、モジュレータ、サンプルのデータ |
| 4. 実務 | 実際のファイルを扱う人 | 読み方、版の違い、落とし穴、安全、道具 |

例には、sf2.js に同梱の `sample/emuaps_8mb.sf2` (7,604,214 バイト) を使います。E-mu の GM 音色のバンクで、版は 2.01、プリセットとインストゥルメントが 136 個ずつ、サンプルが 526 個あります (`sm24` はありません)。

# レベル 1: 入門

## SoundFont とは

SoundFont は、楽器の音 (録音した波形) と、それをどう鳴らすか (音の高さ・音量の変化・鍵盤の範囲など) をまとめて入れる形式です。
MIDI の演奏データ ([IO_MIDI の Format](https://github.com/yoya/IO_MIDI/wiki/Format)) を鳴らすソフトウェア音源 (FluidSynth など) が、音色の素材として読み込みます。

E-mu Systems と Creative Technology が作りました。今使われているのは 2.01 と、24 ビットのサンプルに対応した 2.04 です。

## 全体の形

SoundFont 2 は RIFF 形式です (WAV と同じ入れ物。[IO_WAV の Format](https://github.com/yoya/IO_WAV/wiki/Format))。RIFF の中に 3 つの LIST があります。

![SoundFont 2 ファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/sf2.js/images/sf2-overview.svg)

1. **INFO**: 版、対象の音源、バンクの名前、作者などの文字情報。
2. **sdta**: 全部のサンプル (波形) を 1 本につなげたもの。
3. **pdta**: 音色の組み立て。どの波形を、どの鍵盤の範囲で、どんなパラメータで鳴らすかを、9 つの表 (サブチャンク) で表します。

音色は 2 段の組み立てです。

- **プリセット**: MIDI のバンクとプログラム番号で選ぶ、外から見える音色。鍵盤の範囲などで分けた「ゾーン」ごとに、インストゥルメントを選びます。
- **インストゥルメント**: ゾーンごとに、サンプルと、その鳴らし方のパラメータ (ジェネレータ) を決めたもの。
- **サンプル**: sdta の中の波形の位置、ループの位置、周波数、元の音程。

sf2.js はこれを `Preset → Zone[] → Instrument → Zone[] → Sample` のオブジェクトの木にします ([[設計|Design]] の「model.js」)。

# レベル 2: 基礎

## チャンクの見分け方

どのチャンクも「4 文字の ID」「4 バイトの大きさ」「中身」の順です。大きさには先頭の 8 バイトを含みません。大きさが奇数なら、中身の後ろに詰め物の 1 バイトが入ります。
`RIFF` と `LIST` は、中身の先頭 4 バイトが種類 (`sfbk`, `INFO`, `sdta`, `pdta`) で、その後にサブチャンクが並びます。

| LIST | サブチャンク | 中身 | sf2.js |
|---|---|---|---|
| INFO | `ifil` (必須) | SoundFont の版 (u16 の major, minor) | `sf.info.ifil` (`'2.1'` のような文字列) |
| | `isng` (必須) | 対象の音源 (例 `EMU8000`) | `sf.info.isng` |
| | `INAM` (必須) | バンクの名前 | `sf.info.INAM` |
| | `irom`, `iver` | ROM の名前と版 | `sf.info.irom`, `sf.info.iver` |
| | `ICRD`, `IENG`, `IPRD`, `ICOP`, `ICMT`, `ISFT` | 作成日、作者、製品、著作権、コメント、作ったツール | `sf.info` の同じ名前のキー |
| sdta | `smpl` | 16 ビットのサンプル | `readPcm()`, `getSampleData()` |
| | `sm24` (2.04) | 24 ビットにするための下位 8 ビット | 使えるときだけ使う (`sf.has24bit`) |
| pdta | `phdr` `pbag` `pmod` `pgen` | プリセットの層 | `sf.hydra.phdr` など |
| | `inst` `ibag` `imod` `igen` | インストゥルメントの層 | `sf.hydra.inst` など |
| | `shdr` | サンプルの見出し (位置、ループ、周波数など) | `sf.hydra.shdr` |

INFO の文字列は NUL で終わり、偶数長です。sf2.js は INFO のうち上の表の ID だけを読みます。

## 数はリトルエンディアン

2 バイトや 4 バイトの数は、下の桁のバイトが先に来ます (リトルエンディアン)。たとえば `44 ac 00 00` は 0xac44 = 44100 です。

## 実際のバイト列

`emuaps_8mb.sf2` を `xxd` で見ると、先頭はこうなっています。

```
00000000: 5249 4646 ee07 7400 7366 626b 4c49 5354  RIFF..t.sfbkLIST
00000010: a800 0000 494e 464f 6966 696c 0400 0000  ....INFOifil....
00000020: 0200 0100 494e 414d 1600 0000 384d 4247  ....INAM....8MBG
00000030: 4d20 452d 4d75 2041 5053 2052 6576 2042  M E-Mu APS Rev B
00000040: 0000 6973 6e67 0a00 0000 452d 6d75 2031  ..isng....E-mu 1
00000050: 304b 3100 4945 4e47 0200 0000 0000 4953  0K1.IENG......IS
```

- 0 バイト目の `RIFF` の大きさ `ee 07 74 00` (7,604,206) は、ファイル全体 (7,604,214) から 8 を引いたもの。続く `sfbk` が種類です。
- 12 バイト目から `LIST` (大きさ 168) の `INFO`。`ifil` の `02 00 01 00` は版 2.01 です。
- `INAM` は大きさ 22 で、`8MBGM E-Mu APS Rev B` (20 文字) の後に NUL が 2 つ。文字列を偶数長にするための NUL です。
- このファイルでは、仕様の構造の記述 (`ifil`, `isng`, `INAM` …) と違い、`INAM` が `isng` より先にあります。

sdta の `LIST` は 188 (0xbc) バイト目、pdta の `LIST` は 7,388,132 (0x70bbe4) バイト目から始まります。

```
000000c4: 7364 7461 736d 706c 14bb 7000 da00 9204  sdtasmpl..p.....

0070bbe0: 0000 0000 4c49 5354 0a4c 0300 7064 7461  ....LIST.L..pdta
0070bbf0: 7068 6472 5614 0000 436f 6e74 7261 2042  phdrV...Contra B
0070bc00: 6173 7300 0002 ca00 3030 3200 2b00 0000  ass.....002.+...
0070bc10: 0000 0000 0000 00f0 3cc4 e001 1000 5069  ........<.....Pi
0070bc20: 616e 6f20 3100 0000 0000 0000 0000 0000  ano 1...........
0070bc30: 0000 0000 0000 0200 0000 0000 0000 0000  ................
```

- 0xc4 の `sdta` が種類で、続く `smpl` の大きさ `14 bb 70 00` (7,387,924) は、16 ビットで 3,693,962 サンプル分。続く `da 00`, `92 04` … が波形です。
- `phdr` の大きさ `56 14 00 00` (5,206) は、38 バイトのレコード 137 個分 (136 個のプリセットと終端の EOP)。
- 最初のレコードは名前 `Contra Bass` の後に NUL があり、その後ろの `00 02 ca 00 30 30 32 00` は名前の 20 バイトの残りです (中身に意味はありません)。続く `2b 00` がプログラム番号 43、`00 00` がバンク 0、`00 00` が pbag の開始番号 0 です。
- 0x70bc1e から次のレコード `Piano 1` (プログラム 0、バンク 0、pbag の開始番号 `02 00` = 2)。

## sf2.js で見る

`parseSoundFont()` の結果の `sf.riff` がチャンクの木、`sf.info` が INFO、`sf.hydra` が pdta の 9 つの表です。

```js
import { readFileSync } from 'node:fs';
import { parseSoundFont } from './src/soundfont.js';

const file = readFileSync('sample/emuaps_8mb.sf2');
const sf = parseSoundFont(file.buffer.slice(file.byteOffset, file.byteOffset + file.byteLength));
const show = (c, indent = '') => {
    console.log(`${indent}${c.id}${c.type ? ' ' + c.type : ''}  offset ${c.offset}  size ${c.size}`);
    for (const child of c.children || []) show(child, indent + '  ');
};
show(sf.riff);
console.log(sf.info);
console.log(sf.hydra.phdr[1]);
console.log(sf.hydra.pgen[3]);
```

```
RIFF sfbk  offset 8  size 7604206
  LIST INFO  offset 20  size 168
    ifil  offset 32  size 4
    INAM  offset 44  size 22
    isng  offset 74  size 10
    IENG  offset 92  size 2
    ISFT  offset 102  size 66
    ICMT  offset 176  size 2
    ICOP  offset 186  size 2
  LIST sdta  offset 196  size 7387936
    smpl  offset 208  size 7387924
  LIST pdta  offset 7388140  size 216074
    phdr  offset 7388152  size 5206
    pbag  offset 7393366  size 1108
    pmod  offset 7394482  size 15830
    pgen  offset 7410320  size 1488
    inst  offset 7411816  size 3014
    ibag  offset 7414838  size 7284
    imod  offset 7422130  size 17890
    igen  offset 7440028  size 139936
    shdr  offset 7579972  size 24242
{
  ifil: '2.1',
  INAM: '8MBGM E-Mu APS Rev B',
  isng: 'E-mu 10K1',
  IENG: '',
  ISFT: 'E-mu Systems SoundFont Designer, Beta 2.02a, 2/28/96:SFEDT v1.28:',
  ICMT: '',
  ICOP: ''
}
{
  name: 'Piano 1',
  preset: 0,
  bank: 0,
  bagIndex: 2,
  library: 0,
  genre: 0,
  morphology: 0
}
{ oper: 43, rawAmount: 22784, amount: { lo: 0, hi: 89 } }
```

- `offset` は中身の先頭 (ID と大きさの 8 バイトの後)、`size` は中身のバイト数です。`RIFF` と `LIST` の `offset` は種類の 4 文字の位置です。
- `ifil` は `major.minor` をそのまま 10 進でつないだ文字列で、版 2.01 (minor = 1) は `'2.1'`、2.04 は `'2.4'` になります。
- ブラウザでは [ビューア](https://yoya.github.io/sf2.js/viewer/) で INFO、プリセット、インストゥルメント、サンプルを見られます (チャンクの木は出しません。[[ビューア|Viewer]])。

# レベル 3: 詳細

## pdta のレコード

pdta のサブチャンクは、決まった大きさのレコードの配列です。どの表も、最後に終端のレコードが 1 つ付きます (`phdr` は EOP、`inst` は EOI、`shdr` は EOS。ほかの表は値が 0 などのレコード)。

![pdta のレコードのバイト配置](https://raw.githubusercontent.com/wiki/yoya/sf2.js/images/sf2-records.svg)

| サブチャンク | 1 レコードの大きさ | 中身 | sf2.js のキー (`sf.hydra`) |
|---|---|---|---|
| `phdr` | 38 | 名前 (20)、プログラム番号 (u16)、バンク (u16)、pbag の開始番号 (u16)、予約 (u32 × 3) | `name`, `preset`, `bank`, `bagIndex`, `library`, `genre`, `morphology` |
| `pbag` / `ibag` | 4 | ジェネレータの開始番号 (u16)、モジュレータの開始番号 (u16) | `genIndex`, `modIndex` |
| `pmod` / `imod` | 10 | ソース (u16)、行き先 (u16)、量 (s16)、量のソース (u16)、変換 (u16) | `srcOper`, `destOper`, `amount`, `amtSrcOper`, `transOper` |
| `pgen` / `igen` | 4 | ジェネレータの番号 (u16)、値 (2 バイト、型は番号で決まる) | `oper`, `rawAmount` (u16 のまま), `amount` (解釈した値) |
| `inst` | 22 | 名前 (20)、ibag の開始番号 (u16) | `name`, `bagIndex` |
| `shdr` | 46 | 下の「サンプルの見出し」 | `name`, `start`, `end` ほか |

- sf2.js は、この表の形を `src/hydra.js` の `RECORD_LAYOUTS` に持ち、そのとおりに読みます。チャンクの大きさがレコードの大きさの倍数でないか、レコードが 1 つも無ければ `RiffError` です。
- 名前は 20 バイトのうち最初の NUL の手前までを文字にし、末尾の空白を取ります。20 バイトちょうどの名前は NUL で終わりません。
- `phdr` の `preset` は MIDI のプログラム番号で、sf2.js のプリセットのオブジェクトでは `program` です。
- `library`, `genre`, `morphology` は予約で、使われていません。`emuaps_8mb.sf2` の最初のプリセットのように、0 でない値が入っていることがあります。

## プリセットからサンプルまでのたどり方

レコードどうしは番号 (インデックス) でつながっています。「このレコードの開始番号」から「次のレコードの開始番号」の手前までが、そのレコードの範囲です。終端のレコードがあるので、最後のレコードにも「次」があります。

![プリセットからサンプルまでのたどり方](https://raw.githubusercontent.com/wiki/yoya/sf2.js/images/sf2-hierarchy.svg)

1. `phdr[i]` のゾーンは、`pbag` の `phdr[i].bagIndex` から `phdr[i + 1].bagIndex` の手前まで。
2. ゾーン (`pbag[b]`) のジェネレータは、`pgen` の `pbag[b].genIndex` から `pbag[b + 1].genIndex` の手前まで。モジュレータも同じく `modIndex` で `pmod` から取ります。
3. 最後のジェネレータが `instrument` (41) なら、その値が `inst` の番号です。
4. `inst[j]` から同じように `ibag`、`igen` / `imod` をたどり、最後のジェネレータが `sampleID` (53) なら、その値が `shdr` の番号です。
5. `shdr` の開始・終わりの位置で、`smpl` の波形を切り出します。

最後のジェネレータが `instrument` / `sampleID` でない最初のゾーンは「グローバルゾーン」で、ほかのゾーン全部に効く既定値です。2 番目以降のゾーンで終端のジェネレータが無いものは、仕様では無視します。

図の Piano 1 では、`pbag[2]` がグローバルゾーン (ジェネレータは `delayModLFO` と `freqModLFO`、モジュレータは 8 個)、`pbag[3]` (鍵盤 0〜89) と `pbag[4]` (鍵盤 90〜108) がどちらもインストゥルメント 1 (Piano 1) を使うゾーンです。

sf2.js の `buildModel()` はこの順にたどって、次のようにします ([[設計|Design]] の「ゾーンの組み立て」)。

| ファイルの中 | sf2.js |
|---|---|
| グローバルゾーン | `preset.globalZone`, `instrument.globalZone` (無ければ `null`) |
| 終端のジェネレータのあるゾーン | `preset.zones[]`, `instrument.zones[]` |
| `instrument` / `sampleID` の値 | `zone.instrument`, `zone.sample` (同じオブジェクトを共有する) |
| 終端のジェネレータの無い 2 番目以降のゾーン | 捨てて、`sf.warnings` に入れる |
| 範囲外の `instrument` / `sampleID` | `null` にして、`sf.warnings` に入れる |
| 逆向き (どのプリセットがインストゥルメントを使うか) | `instrument.usedBy`, `sample.usedBy` |

```js
const preset = sf.findPreset(0, 0);           // Piano 1
const zone = preset.zones[0];                 // pbag[3]
const instZone = zone.instrument.zones[0];    // ibag[6]
console.log(zone.keyRange, instZone.keyRange, instZone.sample.name);
// { lo: 0, hi: 89 } { lo: 0, hi: 28 } Piano E0       R
```

## ジェネレータ

ジェネレータは「番号と値」の組で、音の鳴らし方のパラメータを表します。番号は 0〜60 で、sf2.js の `GENERATORS` (`src/generators.js`) に、名前、値の型、単位、既定値の表があります。よく使うものは次のとおりです。

| 番号 | 名前 | 型 | 単位 | 内容 |
|---:|---|---|---|---|
| 8 | initialFilterFc | s16 | abscent | ローパスフィルタの周波数 (既定 13500 = 約 20 kHz) |
| 17 | pan | s16 | 0.1 % | 左右の位置 (-500 左 〜 500 右) |
| 33〜38 | delayVolEnv 〜 releaseVolEnv | s16 | timecent (37 は cB) | 音量のエンベロープ (遅れ・立ち上がり・保持・減衰・持続・余韻) |
| 41 | instrument | u16 | 番号 | 使うインストゥルメント (プリセットの層だけ) |
| 43 | keyRange | 範囲 | ノート番号 | 鍵盤の範囲 |
| 44 | velRange | 範囲 | ベロシティ | ベロシティの範囲 |
| 48 | initialAttenuation | s16 | cB | 音量を下げる量 |
| 51 / 52 | coarseTune / fineTune | s16 | 半音 / セント | 音程の調整 |
| 53 | sampleID | u16 | 番号 | 使うサンプル (インストゥルメントの層だけ) |
| 54 | sampleModes | u16 | | ループの仕方 (0 ループしない、1 ループし続ける、3 鍵盤を離すまでループ) |
| 57 | exclusiveClass | u16 | | 同じ値のゾーンどうしは同時に鳴らない (ハイハットなど) |
| 58 | overridingRootKey | s16 | ノート番号 | サンプルの元の音程を上書きする (-1 なら上書きしない) |

- 値は 2 バイトです。sf2.js の `decodeGenAmount()` は、範囲 (43, 44) なら `{lo, hi}` (下位バイトが lo)、41, 53, 54, 57 なら符号無し、それ以外は符号付きにします。元の値は `rawAmount` に残ります。
- 単位は対数のものが多く、timecent は 2^(値/1200) 秒、abscent は 8.176 × 2^(値/1200) Hz、cB は 1/10 dB です。sf2.js の `formatGenAmount()` で換算した文字列にできます ([[設計|Design]] の「generators.js」)。
- `keyRange` はゾーンの最初、`velRange` は最初か `keyRange` の直後、`instrument` / `sampleID` は最後に置きます。sf2.js は、それ以外の位置にある `keyRange` / `velRange` を範囲として使わず、警告を出します。
- プリセットの層の値は、インストゥルメントの層の値に足すオフセットです。サンプルの位置 (0〜4, 12, 45, 50) や `sampleModes` などは、インストゥルメントの層でしか使えません。
- 実際に鳴らす値は、インストゥルメントのゾーンの値 (無ければグローバルゾーンの値、それも無ければ既定値) に、プリセットのゾーンの値 (無ければグローバルゾーンの値) を足したものです。sf2.js はこの計算をしません ([[設計|Design]] の「既知の制限」)。

`emuaps_8mb.sf2` の `pgen[3]` は `2b 00 00 59` で、番号 0x2b = 43 (keyRange)、値の下位バイト 0x00 が lo、上位バイト 0x59 = 89 が hi です。

## モジュレータ

モジュレータは「どのコントローラ (ソース) が、どのジェネレータ (行き先) を、どれだけ (量) 動かすか」です。ソースは 16 ビットに詰めてあります (SFModulator)。

![モジュレータのソースのビット配置](https://raw.githubusercontent.com/wiki/yoya/sf2.js/images/sf2-modsource.svg)

| ビット | 内容 | sf2.js (`decodeModSource()`) |
|---|---|---|
| 0〜6 | 番号。CC が 0 なら 0 なし、2 ベロシティ、3 ノート番号、10 ポリフォニック・プレッシャー、13 チャンネル・プレッシャー、14 ピッチホイール、16 ピッチホイールの感度、127 リンク。CC が 1 なら MIDI のコントロールチェンジ番号 | `index`, `controller` |
| 7 | CC: 1 なら MIDI のコントロールチェンジ | `cc` |
| 8 | D: 向き (0 で値が増えると増える) | `direction` (`'min→max'` / `'max→min'`) |
| 9 | P: 極性 (0 で片側、1 で両側) | `polarity` (`'unipolar'` / `'bipolar'`) |
| 10〜15 | カーブの種類 (0 直線、1 凹、2 凸、3 スイッチ) | `type` |

- 行き先 (`destOper`) はジェネレータの番号です。最上位ビット (0x8000) が立っていれば、下位 15 ビットの番号のモジュレータへのリンクで、sf2.js の `destName` は `link→mod#N` になります。
- 変換 (`transOper`) は 0 が linear、2 が absolute (絶対値) です。
- 量のソース (`amtSrcOper`) は、量をさらに動かすソースです。使わなければ 0 (なし) です。
- 仕様では、どのファイルにも暗黙に入っている既定のモジュレータ (ベロシティで音量を下げる、など) があります。sf2.js はそれを足しません。

## サンプルの見出し (shdr)

| 位置 | 大きさ | 内容 | sf2.js のキー |
|---|---|---|---|
| 0 | 20 | 名前 | `name` |
| 20 | 4 | 開始 (smpl の先頭からのサンプル番号) | `start` |
| 24 | 4 | 終わり (この番号のサンプルは含まない) | `end` |
| 28 | 4 | ループの開始 | `startLoop` |
| 32 | 4 | ループの終わり (この番号のサンプルは含まない) | `endLoop` |
| 36 | 4 | サンプリング周波数 | `sampleRate` |
| 40 | 1 | 元の音程 (MIDI のノート番号) | `originalPitch` |
| 41 | 1 | 音程の補正 (符号付き、セント) | `pitchCorrection` |
| 42 | 2 | ステレオの相手の shdr の番号 | `sampleLink` (相手のオブジェクトは `linkedSample`) |
| 44 | 2 | 種類 (1 モノラル、2 右、4 左、8 リンク。ROM なら 0x8000 を足す) | `sampleType` (名前は `sampleTypeName`、ROM なら `isRom`) |

`emuaps_8mb.sf2` の `shdr[4]` は次の 46 バイトです。

```
50 69 61 6e 6f 20 45 30 20 20 20 20 20 20 20 52 00 00 00 00   "Piano E0       R"
99 36 00 00   01 c6 00 00   29 98 00 00   f9 c5 00 00   44 ac 00 00   3c   00   00 00   01 00
```

開始 13977、終わり 50689、ループ 38953〜50681、44100 Hz、元の音程 60、補正 0、モノラルです。
このサンプルを使う igen には `overridingRootKey` = 51 があり、鳴らすときは shdr の 60 ではなく 51 を元の音程にします。

`smpl` の中では、各サンプルの後に 0 のサンプルを 46 個以上置くことになっています。ループの前後には 8 サンプル以上の余裕が要ります。

## サンプルのデータ (smpl と sm24)

`smpl` は 16 ビット符号付き・リトルエンディアンの PCM を全部つなげたものです。ステレオのサンプルも左右を別のサンプルとして持ち、`sampleLink` で組にします。

2.04 では `sm24` に、各サンプルの下位 8 ビットを 1 バイトずつ同じ順に並べられます。24 ビットの値は「smpl の値 × 256 + sm24 の値」です。

sf2.js の `readPcm()` は -1〜1 の `Float32Array` にします。

| 場合 | 計算 |
|---|---|
| sm24 を使わない | smpl の値 / 32768 |
| sm24 を使う | (smpl の値 × 256 + sm24 の値) / 8388608 |

sm24 は、`ifil` が 2.04 以上で、大きさが smpl のサンプル数 (奇数なら詰め物の 1 を足す) と合うときだけ使います。合わなければ警告を出して 16 ビットで読みます。ROM のサンプル (`isRom`) は中身がファイルに無いので、`getSampleData()` は空のデータを返します。

# レベル 4: 実務

## 仕様どおりの読み方

1. `RIFF` と `sfbk` を確かめ、`INFO`, `sdta`, `pdta` の 3 つの LIST を読みます。
2. `ifil` で版を確かめます。major が 2 でなければ、構造が違うものとして扱います。
3. pdta の 9 つのサブチャンクが、それぞれレコードの大きさの倍数であることを確かめます。
4. 各表の開始番号が単調に増え、参照先の表のレコード数を超えないことを確かめてから、たどります。

sf2.js は `parseSoundFont()` で次の順に読みます ([[設計|Design]] の「soundfont.js」)。

| 段階 | 層 | すること |
|---|---|---|
| 1 | `riff.js` | チャンクの木を作る。奇数長の詰め物を飛ばす。チャンクがファイルからはみ出したら `RiffError` |
| 2 | `soundfont.js` | `sfbk` と 3 つの LIST を ID で探す (順番は問わない)。無ければ `RiffError` |
| 3 | `hydra.js` | 9 つの表を読み、開始番号の順と範囲を確かめる。だめなら `RiffError` |
| 4 | `model.js` | ゾーンを組み立て、プリセット → インストゥルメント → サンプルの木にする |
| 5 | `soundfont.js` | 重複したチャンク、`ifil`、`smpl`、`sm24`、サンプルとループの位置を確かめ、警告を出す |

## 版や拡張の違い

| 版 | 違い |
|---|---|
| 2.00 / 2.01 | 16 ビットのサンプル。今あるファイルの多く |
| 2.04 | `sdta` に `sm24` を足して 24 ビットにできる。読めない音源は `sm24` を無視して 16 ビットで鳴らす |
| SF3 (非公式) | MuseScore などが使う、`smpl` を Ogg Vorbis で圧縮した形。公式の版ではない |

sf2.js は `ifil` の major を確かめず、`smpl` を常に 16 ビットの PCM として読むので、SF3 の圧縮したサンプルは正しく読めません。

## よくある落とし穴

- **終端のレコード**: 表の最後のレコードは本物のプリセットなどではありません。数えるときは 1 つ引きます。sf2.js は名前によらず最後のレコードを除き、名前が EOP / EOI / EOS でなければ警告を出します。
- **グローバルゾーン**: 最初のゾーンに `instrument` / `sampleID` が無ければ、それは既定値のゾーンです。音を鳴らすゾーンとして扱わないようにします。
- **同じバンク・番号のプリセット**: 重なっていることがあります。sf2.js は警告を出し、`findPreset()` はファイルの中で最初のものを返します。
- **ドラム**: MIDI のチャンネル 10 (ドラム) は、バンク 128 のプリセットを使うのが慣習です。`emuaps_8mb.sf2` にもバンク 128 のプリセット (Jazz、Brush など) があります。
- **名前の残り**: 名前の NUL の後ろにゴミが残っていることがあります (`emuaps_8mb.sf2` の `Contra Bass`)。最初の NUL までで切ります。
- **名前の文字コード**: 仕様では ASCII ですが、UTF-8 や Shift_JIS のファイルもあります。sf2.js は自動では ASCII / UTF-8 / Latin-1 までを判定し、Shift_JIS などは `encoding` で指定します ([[設計|Design]] の「文字コード」)。
- **元の音程**: shdr の `originalPitch` より、igen の `overridingRootKey` が優先です。
- **プリセットの値は足す**: プリセットの層のジェネレータを、絶対値 (秒や Hz) として読まないようにします。sf2.js のビューアは `formatGenAmount(oper, amount, true)` で相対値として表示します。
- **チャンクの順番**: LIST と pdta の中の順番は仕様で決まっていますが、INFO の中は仕様の記述と違う順のファイルがあります (`emuaps_8mb.sf2` も)。ID で探すほうが安全です。

## 安全

SoundFont を読むプログラムでは、次の点に気を付けます。sf2.js がどう扱うかも書きます。

| 気を付けること | sf2.js |
|---|---|
| チャンクの大きさがファイルや親の残りより大きい | `RiffError` |
| 表の大きさがレコードの大きさの倍数でない、レコードが 0 個 | `RiffError` |
| `bagIndex`, `genIndex`, `modIndex` が減っている、参照先の表の外を指す | `RiffError` (この確かめの後は範囲を信じてたどる) |
| `instrument`, `sampleID` が表の外を指す | `null` にして警告 |
| サンプルの位置が `smpl` の外、開始 > 終わり、ループがサンプルの外 | 警告。PCM は `smpl` の範囲に切り詰める |
| 名前に HTML として解釈される文字がある | ビューアは名前をテキストとして DOM に入れる (`innerHTML` を使わない) |

## 道具

| 道具 | 使い方 |
|---|---|
| [sf2.js のビューア](https://yoya.github.io/sf2.js/viewer/) | ブラウザでプリセット・インストゥルメント・サンプルを見て、鳴らす ([[ビューア|Viewer]]) |
| `xxd file.sf2 \| head` | 先頭のチャンクをバイト列で見る |
| `fluidsynth -F out.wav file.sf2 song.mid` | SoundFont で MIDI を鳴らして WAV にする |
| Polyphone | SoundFont を開いて編集する GUI のエディタ |
| [IO_SoundFont](https://github.com/yoya/IO_SoundFont/wiki) | PHP で中身を出す (`sfdump.php`)、木を出す (`sftree.php`) |

## sf2.js でどこまで読めるか

- INFO の文字列と版、pdta の 9 つの表、`smpl` と `sm24` の PCM を読みます。プリセットからサンプルまでのオブジェクトの木を作ります。
- .sf2 への書き出しはできません。ジェネレータの実効値の計算 (既定値、グローバルゾーン、プリセットのオフセットを合わせる) と、既定のモジュレータはしません。
- そのほかの制限は [[設計|Design]] の「既知の制限」にあります。

## 仕様

- [SoundFont Technical Specification 2.04](https://www.polyphone.io/doc/files/sf_specifications_v2.04.pdf) (E-mu Systems / Creative Technology。Polyphone が公開している写し)
- [SoundFont 2.00 の仕様のテキスト版](https://samples.ffmpeg.org/A-codecs/sf/sf2.txt)
- [IO_SoundFont の SoundFont 2 形式](https://github.com/yoya/IO_SoundFont/wiki/Format) (同じ形式の PHP 版での解説)
