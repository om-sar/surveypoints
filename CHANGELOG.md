# Changelog

## [v1.3.3] - 2026-12-22
### Fixed
- 重複していたHTML構造を解消し、単一HTMLとして再構成
- UTF-8エンコード崩れによる絵文字の文字化け（AR表示・ミニマップ・見出し・カラーパレット等）をすべて復元
- `tokyoToJgdLatLon` を3パラメータ地心直交座標変換（Bessel 1841 → GRS80、Bowring逆変換）に修正
- `planeXYToLatLon` に `NF / MF`（曲率半径比）と高次項を補完し、平面直角座標⇄緯度経度の逆投影精度を改善
- `extractHexColorFromText` における `#FFFFFF` / `#000000` 除外判定の不具合を修正
- `formatPointLabel(pt)` を `selectSimaPointByIndex` および入力編集イベントで統一適用

### Added / Changed
- 日本測地系変換ON時に、元のX・Y座標入力欄へ赤い取り消し線（`.input-strikethrough`）を付与して視覚的に判別しやすく改善
- `#jgd-converted-box` に3パラメータ近似変換の誤差注記を復元
- 未使用変数 `minimapHeadingUp` および不要な回転処理 `rotRad = 0` を削除し、コードを整理

## [v1.3.2] - 2026-12-22
- 画地結線ミニマップ・AR省電力トグル等の調整
