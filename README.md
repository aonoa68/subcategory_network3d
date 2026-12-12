# subcategory_network3d

**場所のサブカテゴリの隣接関係を3次元のネットワークとして描くページ。**

公開先: https://aonoa68.github.io/subcategory_network3d/

## もとになった発表

小野原彩香・大内啓樹「**場所の感情地図 －テキスト埋め込みと空間的近接性による環境段階モデルの検証－**」
地理情報システム学会 第34回学術研究発表大会、2025年11月1日。

[researchmap](https://researchmap.jp/aonohr/published_papers/51500292)

**本リポジトリはこの発表の付録にあたる。**

## 中身

`index.html` 1枚（Plotly 2.35.2）。ビルドは不要で、開けば動く。

ノードは場所のサブカテゴリ（`forest`, `canyon`, `mountain_stream`, `dam_power`,
`cape_coast`, `estuary_mangrove`, `sea_cave`, `wetland_plain`, `alpine_volcano` …）、
エッジはサブカテゴリ間の隣接。**3次元で回しながら、どのカテゴリが近いかを見るためのもの。**

隣接の定義そのものは、分析側のリポジトリにある
[`place_subcategory_neighbors.csv`](https://github.com/aonoa68/GISA2025_mantel_analysis/blob/main/place_subcategory_neighbors.csv)。

## 分析側のリポジトリ

[**aonoa68/GISA2025_mantel_analysis**](https://github.com/aonoa68/GISA2025_mantel_analysis)
— Mantel 検定による分析ノートブックとデータ。
DOI: [10.5281/zenodo.17432950](https://doi.org/10.5281/zenodo.17432950)

手法の解説は [Mantel 検定](https://aonoa68.github.io/worlds/mantel/) にある。

## ライセンス

MIT（[`LICENSE`](LICENSE)）。
