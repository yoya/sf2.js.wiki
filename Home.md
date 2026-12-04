# 紹介

sf2.js は、SoundFont 2 (.sf2) ファイルを解釈する JavaScript ライブラリと、ブラウザで中身を見るビューアです。
プリセット → インストゥルメント → サンプルのつながりをオブジェクトの木にし、ジェネレータ (単位を換算した値)、モジュレータ、サンプルの PCM を取り出せます。
依存ライブラリもビルドも無く、ブラウザと Node.js の両方で ES モジュールとして動きます。

ライセンスは MIT です。

- デモ: https://yoya.github.io/sf2.js/viewer/

# 概要

## インストール

npm には登録していません。リポジトリを取ってきて `src/` を使います。

```
% git clone https://github.com/yoya/sf2.js.git
```

- ブラウザでは ES モジュールを読むため、`file://` ではなく HTTP サーバ経由で開きます (`npm run serve` は `python3 -m http.server 8000`)。
- Node.js では `import` で読みます (`package.json` は `"type": "module"`)。テストは Node.js 22 で確かめています。

## できること

- RIFF `sfbk` の 3 つの LIST (INFO, sdta, pdta) とサブチャンクを読む (奇数長の詰め物、範囲の確認つき)
- INFO の文字列 (名前、エンジン、作者、ツール、コメント、著作権など) とバージョン。文字コードは自動判定 (ASCII / UTF-8 / Latin-1) か指定 (Shift_JIS など)
- pdta の 9 チャンクを生のレコード配列にする (`sf.hydra`)。インデックスの順序と範囲を確かめる
- プリセット → ゾーン → インストゥルメント → ゾーン → サンプルのオブジェクトの木 (逆向きの `usedBy` つき)
- ジェネレータの名前、型、単位、既定値の表と、単位を換算した文字列 (timecent → 秒、abscent → Hz、cB → dB など)
- モジュレータのソース (SFModulator) のビットの解読
- サンプルの PCM を Float32Array にする (16 ビットの smpl、sm24 が使えれば 24 ビット。ROM サンプルは空)
- ビューア: 一覧と絞り込み、キーレンジの図、ゾーンの表、波形とループの継ぎ目、再生

できないこと: .sf2 への書き出し、ジェネレータを効かせた発音 (音源としての合成)。

# ページ一覧

| ページ | 内容 |
|---|---|
| [SoundFont 2 形式](https://github.com/yoya/sf2.js/wiki/Format) | .sf2 ファイルの中身の並び (チャンク、pdta のレコード、プリセットからサンプルまでの参照) を図で説明 |
| [設計](https://github.com/yoya/sf2.js/wiki/Design) | 層の構成、各層のデータの形、ゾーンの組み立て、エラーと警告、既知の制限 |
| [利用方](https://github.com/yoya/sf2.js/wiki/Usage) | 読み込み・プリセットからサンプルをたどる・ジェネレータを表示する・PCM を鳴らすコード例 |
| [機能](https://github.com/yoya/sf2.js/wiki/API) | export される関数・定数と、オブジェクトのプロパティの一覧 |
| [ビューア](https://github.com/yoya/sf2.js/wiki/Viewer) | `viewer/` の使い方と画面の見方 |

SoundFont 2 の構造そのものの解説は [[SoundFont 2 形式|Format]] にあります。PHP 版の解説は [IO_SoundFont の Wiki (SoundFont 2 形式)](https://github.com/yoya/IO_SoundFont/wiki/Format) にあります。

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_SoundFont](https://github.com/yoya/IO_SoundFont/wiki) | 同じ形式を読み書きする PHP 版 |
| [IO_WAV](https://github.com/yoya/IO_WAV/wiki) | 同じ RIFF の形式 |
| [IO_MIDI](https://github.com/yoya/IO_MIDI/wiki) | SoundFont の音色で鳴らす演奏データの形式 |

# テスト

```
% npm test
```

`node --test` で、同梱の `sample/emuaps_8mb.sf2` と合成した RIFF のバイト列を使ったテストを実行します。
