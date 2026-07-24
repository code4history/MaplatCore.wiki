# MaplatCore Wiki（日本語）

MaplatCore Wiki へようこそ。本 Wiki は MaplatCore ライブラリの長文読み物領域です。
チュートリアル・概念解説・FAQ・ギャラリーを置いています。

MaplatCore は Maplat 古地図/絵地図ビューアのコアライブラリです。
各地図の座標を非線形かつ同相な投影で変換し、元の地図を歪めることなく
GPS/正確な地図と連携させます。これを用いたエンドユーザー向けビューアは
[Maplat](https://github.com/code4history/Maplat)、データ作成ツールは
[MaplatEditor](https://github.com/code4history/MaplatEditor) です。

最新のインストール手順・バージョン情報・バッジ・ライセンスについては、まず
[README](../blob/master/README.ja.md) を参照してください。本 Wiki は
**リリース非依存** の読み物を蓄える場所であり、README（玄関）とは役割を分離しています
（ADR-0012）。

## Wiki 索引

- **[Home](Home)** — 英語版トップ
- **[Home.ja](Home.ja)** — 本ページ（日本語）
- **[Tutorials.ja](Tutorials.ja)** — ステップバイステップのチュートリアル
- **[Concepts.ja](Concepts.ja)** — 背景概念・理論解説（TIN 三角分割・非線形同相変換・GPS 連携など）
- **[API-Reference.ja](API-Reference.ja)** — MaplatApp API の概念と利用パターン
- **[FAQ.ja](FAQ.ja)** — よくある質問
- **[Gallery.ja](Gallery.ja)** — 導入事例・スクリーンショット・デモ

**[英語版はこちら / Read this page in English](Home)**

> **インストール手順やバージョン情報をお探しですか？** [README](../blob/master/README.ja.md) を参照してください。

## 関連リポジトリ

MaplatCore は [Code for History](https://github.com/code4history) が運営する
Maplat エコシステムの一部です。

姉妹リポジトリ:

| リポジトリ | 説明 |
|---|---|
| [Maplat](https://github.com/code4history/Maplat) | MaplatCore 上に構築されたエンドユーザー向けビューア（`@maplat/ui`） |
| [MaplatTin](https://github.com/code4history/MaplatTin) | TIN 双方向座標変換ライブラリ（`@maplat/tin`） |
| [MaplatTransform](https://github.com/code4history/MaplatTransform) | 前処理変換ツール（`@maplat/transform`） |
| [MaplatEditor](https://github.com/code4history/MaplatEditor) | Maplat 地図・アプリデータ作成用デスクトップエディタ |

> **エコシステム図**: 現在外部非公開。全容は README の関連節を参照してください。
> 製品サイト: [maplat.jp](https://www.maplat.jp/) ·
> コーポレートサイト: [Nayuta 株式会社](https://www.nayuta-inc.co.jp/)
