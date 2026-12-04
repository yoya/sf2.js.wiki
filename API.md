[[Home]] > [[機能|API]]

# 機能

export される関数・定数と、オブジェクトのプロパティの一覧です。データの作られ方は [[設計|Design]]、コード例は [[利用方|Usage]] にあります。
ふつうは `src/soundfont.js` だけを import します (generators.js の export もここから出ています)。

## src/soundfont.js

| export | 内容 |
|---|---|
| `parseSoundFont(buffer, options)` | `ArrayBuffer` を読み、`SoundFont` を返す。壊れていれば `RiffError`。`options.encoding` は名前と INFO の文字コード (`'auto'` (既定) か `TextDecoder` のラベル、[[設計|Design]] の「文字コード」) |
| `SoundFont` | 結果のクラス (下の表) |
| `RiffError` | 読めないファイルのときに投げる例外 (`Error` のサブクラス、`name` は `'RiffError'`) |
| `SAMPLE_TYPES` | `sampleType` の値 → 名前 (`1: 'mono'`, `2: 'right'`, `4: 'left'`, `8: 'linked'`, `0x8001: 'ROM mono'` など) |
| generators.js の export 全部 | 下の「src/generators.js」 |

### SoundFont

| メソッド | 内容 |
|---|---|
| `findPreset(bank, program)` | バンクとプログラムでプリセットを探す。無ければ `null` |
| `getSampleData(sample)` | `{data, sampleRate, loopStart, loopEnd}`。`data` はサンプル全体の `Float32Array` (-1〜1)、ループ位置はサンプルの先頭からの相対値で、`0`〜`data.length` に切り詰める。ROM サンプルと smpl の無いファイルでは `data` が空 |
| `readPcm(from, to)` | smpl のサンプル番号 `from` から `to` の手前までを `Float32Array` にする (範囲は切り詰める)。sm24 が使えれば 24 ビット |
| `sampleCount` (getter) | smpl のサンプル数 (smpl が無ければ 0) |
| `has24bit` (getter) | sm24 を使っているか |

| プロパティ | 内容 |
|---|---|
| `presets` | Preset の配列 (バンク、プログラムの順) |
| `instruments` | Instrument の配列 (inst の順) |
| `samples` | Sample の配列 (shdr の順) |
| `info` | INFO の値。`ifil` / `iver` は `'2.1'` の形、ほかは文字列 |
| `warnings` | 続けられた問題のメッセージの配列 |
| `hydra` | pdta の生のレコード配列 (`phdr`, `pbag`, `pmod`, `pgen`, `inst`, `ibag`, `imod`, `igen`, `shdr`)。終端のレコードを含む |
| `riff` | `parseRiff()` のチャンクの木 |
| `buffer` | 読んだ `ArrayBuffer` |

### Preset

| プロパティ | 内容 |
|---|---|
| `kind` | `'preset'` |
| `index` | phdr の中の位置 |
| `name` | 名前 |
| `bank`, `program` | バンク、プログラム番号 (phdr の `preset`) |
| `library`, `genre`, `morphology` | phdr の予約フィールド |
| `globalZone` | グローバルゾーン (Zone) か `null` |
| `zones` | Zone の配列 (各 Zone の `instrument` が入る) |

### Instrument

| プロパティ | 内容 |
|---|---|
| `kind` | `'instrument'` |
| `index` | inst の中の位置 (`sf.instruments[index]` と同じ) |
| `name` | 名前 |
| `globalZone` | グローバルゾーン (Zone) か `null` |
| `zones` | Zone の配列 (各 Zone の `sample` が入る) |
| `usedBy` | このインストゥルメントを使う Preset の配列 |

### Zone

| プロパティ | 内容 |
|---|---|
| `index` | ヘッダの中でのバッグの位置 (グローバルゾーンを含めて数える) |
| `generators` | `{oper, name, amount}` の配列 (ファイルの順) |
| `modulators` | Modulator の配列 |
| `keyRange`, `velRange` | `{lo, hi}`。無ければ `{lo: 0, hi: 127}` |
| `instrument` | プリセットのゾーンの参照先 (Instrument)。それ以外は `null` |
| `sample` | インストゥルメントのゾーンの参照先 (Sample)。それ以外は `null` |

### Modulator

| プロパティ | 内容 |
|---|---|
| `src`, `amtSrc` | ソースと量のソース (`decodeModSource()` の結果) |
| `dest` | 行き先のジェネレータの番号 (最上位ビットが立っていれば別のモジュレータへのリンク) |
| `destName` | 行き先の名前 (`'releaseVolEnv'`、リンクなら `'link→mod#N'`) |
| `amount` | 量 (符号付き) |
| `transOper` | 変換の番号 (`transformName()` で名前にする) |

### Sample

| プロパティ | 内容 |
|---|---|
| `kind` | `'sample'` |
| `index` | shdr の中の位置 |
| `name` | 名前 |
| `start`, `end` | smpl の中の位置。`end` は含まない |
| `startLoop`, `endLoop` | ループの位置 (smpl の中の絶対位置)。`endLoop` は含まない |
| `sampleRate` | サンプルレート (Hz) |
| `originalPitch` | 元の音の高さ (MIDI のキー番号) |
| `pitchCorrection` | 音の高さの補正 (cent、符号付き) |
| `sampleLink`, `sampleType` | ステレオの相手の番号と、種類の値 |
| `sampleTypeName` | 種類の名前 (`SAMPLE_TYPES`)。知らない値は `'unknown(N)'` |
| `isRom` | ROM サンプル (`sampleType` の 0x8000) か。ROM のデータはファイルに無い |
| `linkedSample` | ステレオの相手の Sample か `null` |
| `usedBy` | このサンプルを使う Instrument の配列 |

## src/generators.js

| export | 内容 |
|---|---|
| `GENERATORS` | ジェネレータ 0〜60 の `{name, kind, unit, default}` の配列。`kind` は `'s16'` / `'u16'` / `'range'` |
| `GEN` | 名前 → 番号 (`GEN.instrument === 41`, `GEN.sampleID === 53`) |
| `generatorInfo(oper)` | 番号の定義。範囲外なら `unknown(N)` の定義 |
| `decodeGenAmount(oper, raw)` | 16 ビットの生の値を、型に合わせて数値か `{lo, hi}` にする |
| `formatGenAmount(oper, amount, relative = false)` | 単位を換算した文字列。プリセットの値は `relative = true` (オフセットとして表示) |
| `noteName(key)` | キー番号 → ノート名 (`60` → `'C4'`) |
| `decodeModSource(bits)` | SFModulator を `{raw, index, cc, direction, polarity, type, controller}` にする |
| `formatModSource(src)` | ソースの文字列 (`'CC74 (linear, unipolar, min→max)'`)。ソース無しなら `'—'` |
| `transformName(t)` | 変換の名前 (`0: 'linear'`, `2: 'absolute'`) |

## src/riff.js

ふつうは使いません。RIFF の他の形式を読むときに単体で使えます。

| export | 内容 |
|---|---|
| `parseRiff(buffer)` | RIFF のチャンクの木を返す ([[設計|Design]] の「riff.js」) |
| `findChunk(parent, id, type)` | 直下の子から、ID (と LIST の type) が一致する最初のチャンク |
| `readFourCC(view, offset)` | 4 文字の ID を読む |
| `RiffError` | 例外のクラス |

## src/hydra.js

| export | 内容 |
|---|---|
| `parseHydra(buffer, pdta, decode)` | pdta の LIST から 9 種類のレコード配列を作って検証する。`decode` は名前の変換 (省略時は `makeStringDecoder()`) |
| `makeStringDecoder(encoding = 'auto')` | バイト列 → 文字列の関数を作る ([[設計|Design]] の「文字コード」) |
| `readString(view, offset, len, decode)` | 最初の NUL までを `decode` で文字列にする |
| `RECORD_LAYOUTS` | チャンクごとのフィールドの表 |
| `RECORD_SIZES` | チャンクごとのレコードの大きさ (`phdr: 38` など) |
