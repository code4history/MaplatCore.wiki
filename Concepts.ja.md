# 概念解説（日本語）

MaplatCore の背景と理論: 座標変換・ベースマップ切替・POI/レイヤモデル・
Maplat エコシステム全体との関係。

## 目次

- [MaplatCore が提供するもの](#maplatcore-が提供するもの)
- [非線形同相座標変換](#非線形同相座標変換)
- [ベースマップ切替（OpenLayers / Mapbox GL JS / MapLibre GL JS）](#ベースマップ切替openlayers--mapbox-gl-js--maplibre-gl-js)
- [POI とレイヤモデル](#poi-とレイヤモデル)
  - [レイヤ表示属性の 2 階層](#レイヤ表示属性の-2-階層)
- [帰属とライセンス](#帰属とライセンス)
- [イベントモデル](#イベントモデル)
- [Maplat（`@maplat/ui`）との関係](#maplatmaplatuiとの関係)
- [MaplatTin（`@maplat/tin`）との関係](#maplattinmaplattinとの関係)
- [関連項目](#関連項目)

---

## MaplatCore が提供するもの

MaplatCore は Maplat ビューアスタックの**コアライブラリ**です。`MaplatApp`
クラスを公開し、以下を行います:

- 地図・アプリ定義 JSON の読み込み
- 非線形同相 TIN 変換の計算（または事前計算済みデータの読み込み）
- OpenLayers 地図の初期化
- マーカー / ライン / ベクター / POI レイヤ / GPS / イベント API の提供

エンドユーザー向けビューアである [Maplat](https://github.com/code4history/Maplat)
（`@maplat/ui`）は MaplatCore 上に構築され、PWA シェル・UI コンポーネント・
アプリローダープロトコルを追加します。MaplatCore は、同じ変換保証を持つ
地図描画をカスタムアプリへ組込みたい場合の低レベルライブラリです。

## 非線形同相座標変換

Maplat の定義的特性は、古地図を正確な現代地図へ重ね合わせる際に
**元の画像を歪めない** ことです。これは TIN（Triangulated Irregular
Network）変換により実現されます:

- **非線形** — 各三角形が独自のアフィン写像を持ち、全体として滑らかに
  曲げられる変換となります。
- **同相** — 変換は連続かつ連続な逆写像を持ち、元の画像の位相が保存
  されます。折り返しや引き裂きは発生しません。
- **双方向・全単射**（strict モード時）— 古地図上の各点は現代地図上の
  唯一の点へ、その逆も同様に写像されます。

変換ライブラリは独立パッケージとして管理されています:
[`@maplat/tin`](https://github.com/code4history/MaplatTin)（理論は
[MaplatTin Wiki](https://github.com/code4history/MaplatTin/wiki) 参照）。

### strict と loose モード

| 状態 | `strict_status` | 挙動 |
|---|---|---|
| 位相保存 | `STATUS_STRICT` | 双方向の全単射が保証されます |
| 位相崩壊・strict モード | `STATUS_STRICT_ERROR` | 順方向変換のみ。`kinks` プロパティにエッジ交差一覧 |
| 位相崩壊・loose モード | `STATUS_LOOSE` | 双方向変換は可能だが、全単射は**保証されません** |

これが Maplat が古地図を歪めずに正確な現代地図へ重ね合わせる
中核理論保証です。

## ベースマップ切替（OpenLayers / Mapbox GL JS / MapLibre GL JS）

MaplatCore は描画エンジンとして **OpenLayers** を使用します（必須の peer
dependency）。OpenLayers がラスタタイルソースとビューポートを処理します。

**ベクタータイル** については2つのオプション peer dependency をサポートします:

- `mapbox-gl`（`^2.0.0 || ^3.0.0`）— Mapbox ベクタータイル用。
  `mapboxToken` オプションが必要です。
- `maplibre-gl`（`^5.0.0 || ^6.0.0`）— MapLibre ベクタータイル用。トークン不要。

どちらも option オブジェクト（`mapboxgl` / `maplibregl` キー）経由で注入
されるため、バンドラーは未使用側をツリーシェイクできます。

## POI とレイヤモデル

Maplat はポイントデータ（マーカー）を**レイヤ**で管理します。デフォルトレイヤは
`'main'` です。各レイヤは独自のデフォルトアイコン・選択アイコンを持ちます。
POI レイヤはベースマップソースから独立しており、どの地図にも重ねられます。

API は [Tutorials § POI レイヤ管理](Tutorials.ja#4-poi-レイヤ管理) を、
概念モデルは [API-Reference](API-Reference.ja) を参照してください。

### レイヤ表示属性の 2 階層

表示属性（`hide` / `title` / `icon` / `selectedIcon`）は **2 階層**に存在し、
その値がどちらの階層から来たのかが意味を持ちます。

| 階層 | 置き場所 | 所有者 |
|---|---|---|
| **レイヤ メタデータ**（上位） | POI ソース自身の `FeatureCollection.properties` | POI ソース。参照するすべての地図/アプリで共有されます |
| **参照ごとの上書き**（下位） | `setting.pois` の**レイヤ参照（ラッパー）**オブジェクト | 参照している地図/アプリのみ |

レイヤ参照（ラッパー）は `setting.pois` の要素で、
`{ layer: <URL | FeatureCollection>, hide?, title?, icon?, selectedIcon? }`
の形を取ります。外部ファイルを参照し、表示属性だけをこの地図/アプリで上書きします。
**参照先の中身は変更されません。**

上書きの規則:

- 上書きは同名の `FeatureCollection.properties` より **優先** されます。
- 受理するのは上書きキー 4 つのみです。未知キーは **`console.warn` を出して破棄**
  されます。エラーにはしないため、新しいラッパーを古いリリースでも読めます。
- `hide: true`（真偽値 `true` のみ）でこの地図/アプリでの既定を非表示にします。
  `hide: false` や非真偽値は無視され、ソース側の値が残ります。
- cluster の内部キー（`pois` / `id` / `namespaceID`）はラッパーから上書きできません。

受理される `pois` 形式の一覧は
[`README.ja.md § POI 仕様`](../blob/master/README.ja.md) に、API レベルの説明は
[`docs/api/maplat-core.ja.md`](../blob/master/docs/api/maplat-core.ja.md) にあります。

## 帰属とライセンス

Maplat は地図ソースごとに **2 系統の帰属**を独立に保持します。地図画像と、その上に
描かれるデータとで権利者もライセンスも異なりうるためです。

| 概念 | フィールド | 対になるライセンス欄 | 例 |
|---|---|---|---|
| **地図画像帰属** | `attr` | `license`（＋自由記述の `licenseNote`） | `©︎ OpenStreetMap contributors` |
| **データ帰属** | `dataAttr` | `dataLicense`（＋自由記述の `dataLicenseNote`） | `©︎ OpenStreetMap contributors` |

どちらのフィールドも、素の文字列と多言語オブジェクト
（`{ "en": "...", "ja": "..." }`）の両方を受け付けます。

2 系統を分けているからこそ、あるライセンスの古地図画像に、別ライセンスの対応点や
POI データを載せられます。**`ODbL`（Open Database License）は `dataLicense` の値で
あって `license` の値ではありません。** ビルトインの OpenStreetMap ソースは
`license: "Custom"` と `dataLicense: "ODbL"` を持ち、`attr` と `dataAttr` の双方に
`©︎ OpenStreetMap contributors` を設定しています。`Custom` はプリセットのライセンスが
当てはまらない場合に自由記述欄を使うための値です。

> 旧来の Maplat データファイルでは `attr` が唯一の帰属フィールドでした。`dataAttr` は
> 後から追加されたもので、これを持たないソースは単に個別のデータ帰属を持たないという
> 意味です。

## イベントモデル

MaplatCore は `app.addEventListener(type, callback)` でイベントを配信します。
コアイベント:

- `clickMarker` — `evt.detail` にクリックされたマーカーのデータを格納
- `clickMap` — 地図の背景がクリックされたときに発火
- `gps_result` — GPS 位置更新があったときに発火
- `gps_error` — GPS が失敗したときに発火

イベント名はリリース間で安定です。ペイロードスキーマは進化する可能性が
あります。現状は [`docs/api/`](../blob/master/docs/api/) を参照してください。

## Maplat（`@maplat/ui`）との関係

[Maplat](https://github.com/code4history/Maplat) はエンドユーザー向け
ビューアアプリです。MaplatCore を描画コアとして使用し、以下を追加します:

- PWA シェル（マニフェスト・Service Worker・シェア・URL 状態）
- アプリローダープロトコル（アプリ JSON を取得・ソースを管理）
- UI コンポーネント（地図セレクタ・POI リスト・情報バルーン等）
- i18n

エンドユーザー向けのウェブアプリを構築する場合は `@maplat/ui` を直接
使用してください。地図ライフサイクルを低レベルで制御したい場合は
`@maplat/core` を使用します。

## MaplatTin（`@maplat/tin`）との関係

[MaplatTin](https://github.com/code4history/MaplatTin) はスタンドアロンの
TIN 変換ライブラリです。MaplatCore は内部で座標変換に使用します。
MaplatTin は OpenLayers に依存せず、Node.js 環境でオフライン変換計算
（例: [MaplatTransform](https://github.com/code4history/MaplatTransform)
による前処理パイプライン）にも使用できます。

---

**[英語版はこちら / Read this page in English](Concepts)**

## 関連項目

- [Home](Home)
- [Tutorials.ja](Tutorials.ja) — 利用手順
- [API-Reference.ja](API-Reference.ja) — API の概念と利用パターン
- [MaplatTin Wiki](https://github.com/code4history/MaplatTin/wiki) — TIN 理論
- [README](../blob/master/README.ja.md)
