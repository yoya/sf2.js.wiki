[[Home]] > [[利用方|Usage]]

# 利用方

データの形は [[設計|Design]]、関数とプロパティの一覧は [[機能|API]] にあります。
例の出力は、同梱の `sample/emuaps_8mb.sf2` を読んだときのものです。

## 読み込む

`parseSoundFont()` は `ArrayBuffer` を受け取ります。

ブラウザ (URL から):

```js
import { parseSoundFont } from './src/soundfont.js';

const res = await fetch('sample/emuaps_8mb.sf2');
const sf = parseSoundFont(await res.arrayBuffer());
```

ブラウザ (`<input type="file">` から):

```js
input.addEventListener('change', async () => {
    const sf = parseSoundFont(await input.files[0].arrayBuffer());
});
```

Node.js (`Buffer` は大きな `ArrayBuffer` の一部のことがあるので、切り出して渡す):

```js
import { readFileSync } from 'node:fs';
import { parseSoundFont, RiffError } from './src/soundfont.js';

const file = readFileSync('sample/emuaps_8mb.sf2');
try {
    const sf = parseSoundFont(file.buffer.slice(file.byteOffset, file.byteOffset + file.byteLength));
    console.log(sf.presets.length, sf.instruments.length, sf.samples.length);
    console.log(sf.warnings);
} catch (e) {
    if (e instanceof RiffError) console.error('壊れたファイル:', e.message);
    else throw e;
}
```

```
136 136 526
[]
```

## 文字コードを指定する

名前と INFO は、既定では ASCII / UTF-8 / Latin-1 を自動で判定して読みます。日本語の Shift_JIS などで書かれたファイルは指定します。

```js
const sf = parseSoundFont(buffer, { encoding: 'shift_jis' });
```

## INFO を読む

```js
console.log(sf.info);
```

```
{
  ifil: '2.1',
  INAM: '8MBGM E-Mu APS Rev B',
  isng: 'E-mu 10K1',
  IENG: '',
  ISFT: 'E-mu Systems SoundFont Designer, Beta 2.02a, 2/28/96:SFEDT v1.28:',
  ICMT: '',
  ICOP: ''
}
```

## プリセットの一覧

`sf.presets` はバンク、プログラムの順に並んでいます。バンク 128 は打楽器です。

```js
for (const p of sf.presets) {
    console.log(p.bank, p.program, p.name);
}
```

```
0 0 Piano 1
0 1 Piano 2
...
```

## プリセットからサンプルまでたどる

```js
import { noteName } from './src/soundfont.js';

const piano = sf.findPreset(0, 0);
for (const pz of piano.zones) {
    const inst = pz.instrument;
    console.log(`${pz.keyRange.lo}-${pz.keyRange.hi} -> ${inst.name}`);
    for (const iz of inst.zones) {
        const { lo, hi } = iz.keyRange;
        console.log(`  ${noteName(lo)}-${noteName(hi)} ${iz.sample.name}`);
    }
}
```

```
0-89 -> Piano 1
  C-1-E1 Piano E0       R
  F1-A#1 Piano A0       R
  B1-D2 Piano D1       R
...
```

ゾーンの `instrument` / `sample` は、参照先が無いファイルでは `null` になります (そのときは `sf.warnings` に理由が入ります)。

## 逆にたどる

```js
const smp = sf.samples[0];
console.log(smp.name, smp.usedBy.map(i => i.name));          // 使っているインストゥルメント
const inst = sf.instruments[0];
console.log(inst.name, inst.usedBy.map(p => p.name));        // 使っているプリセット
```

## ジェネレータを表示する

プリセットの値はインストゥルメントの値に足すオフセットなので、`formatGenAmount()` の 3 番目の引数を `true` にします。

```js
import { formatGenAmount } from './src/soundfont.js';

const piano = sf.findPreset(0, 0);
for (const g of piano.zones[1].generators) {
    console.log(g.name, formatGenAmount(g.oper, g.amount, true));
}
const iz = piano.zones[0].instrument.zones[0];
for (const g of iz.generators.slice(0, 4)) {
    console.log(g.name, formatGenAmount(g.oper, g.amount));
}
```

```
keyRange F#6–C8 (90–108)
releaseVolEnv +1317 tcent (×2.14)
initialFilterFc -182 cent (×0.9)
instrument 1
keyRange C-1–E1 (0–28)
sustainVolEnv 100 dB
sustainModEnv 100 %
fineTune 50 cent
```

特定のジェネレータを探すときは `GEN` で番号を引きます。ゾーンに無ければ、グローバルゾーン、仕様の既定値の順に見ます (sf2.js はこの合成をしません)。

```js
import { GEN, GENERATORS } from './src/soundfont.js';

function instGen(inst, zone, oper) {
    const find = z => z && z.generators.find(g => g.oper === oper);
    const g = find(zone) || find(inst.globalZone);
    return g ? g.amount : GENERATORS[oper].default;
}
console.log(instGen(piano.zones[0].instrument, iz, GEN.releaseVolEnv));      // 74 (timecent)
console.log(instGen(piano.zones[0].instrument, iz, GEN.chorusEffectsSend));  // 0 (既定値)
```

## モジュレータ

```js
import { formatModSource, transformName } from './src/soundfont.js';

for (const m of piano.zones[0].modulators) {
    console.log(formatModSource(m.src), '->', m.destName, m.amount,
        formatModSource(m.amtSrc), transformName(m.transOper));
}
```

```
noteOnKeyNumber (linear, bipolar, min→max) -> releaseVolEnv -694 — linear
...
```

## サンプルの PCM

```js
const smp = sf.samples[0];
const { data, sampleRate, loopStart, loopEnd } = sf.getSampleData(smp);
console.log(data.length, sampleRate, loopStart, loopEnd);   // 335 44100 316 327
```

`data` は -1〜1 の `Float32Array` です。`loopStart` / `loopEnd` はサンプルの先頭からの位置で、`loopEnd` は含みません。
sm24 チャンクが使えれば (`sf.has24bit`) 24 ビットの精度で変換します。
ROM サンプル (`smp.isRom`) や smpl の無いファイルでは `data` が空なので、鳴らす前に `data.length` を確かめます。

Web Audio で鳴らす (ビューアの `viewer/player.js` と同じやり方):

```js
const ac = new AudioContext();                 // ユーザ操作の中で作る
const buf = ac.createBuffer(1, data.length, sampleRate);
buf.copyToChannel(data, 0);
const src = ac.createBufferSource();
src.buffer = buf;
src.loop = true;
src.loopStart = loopStart / sampleRate;
src.loopEnd = loopEnd / sampleRate;
src.connect(ac.destination);
src.start();
```

元のサンプルレートでそのまま鳴らすので、音の高さは `originalPitch` のままです。

## 生のレコードを見る

モデルに出ない終端のレコードや、ファイルにあるままの値は `sf.hydra` にあります。

```js
console.log(sf.hydra.phdr.at(-1).name);   // 'EOP'
console.log(sf.hydra.pgen[0]);            // { oper: 41, rawAmount: 0, amount: 0 }
```
