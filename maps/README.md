---
type: map-plan
title: OpenStreetMapとの連動（予定）
description: 碑・庭園の位置をOpenStreetMapと対応づけるための準備フォルダ
tags: [OpenStreetMap, 地図, 座標]
---

# OpenStreetMapとの連動（予定）

日中友好庭園と各記念碑の位置を、[OpenStreetMap](https://www.openstreetmap.org/about/eng) と対応づけて記録する予定。2026-12-29時点では準備段階で、座標データはまだ入れていない。

## やりたいこと

- 各碑・庭園施設について、OpenStreetMap上の既存オブジェクト（node / way / relation）があるかを確認し、あればOSM IDとリンクを記録する。
- なければ、現地調査で確認した位置をもとに、OpenStreetMapへの追加を検討する（追加するかどうかは、その時点で判断する）。
- 本リポジトリ側では、調査記録（monuments/、garden/）と地図上の位置を相互に参照できるようにする。

## ファイル

| ファイル | 内容 |
|---|---|
| `places.csv` | 対象一覧。座標・OSM IDは現地確認後に記入する（現在は空欄＝未確認） |
| `places.geojson` | 地図表示用のGeoJSON。確認済みの座標だけを入れる（現在は空） |

## ルール

- **座標は現地で確認したものだけを入れる。** 他の地図サービス（Googleマップ等）から座標やデータを転記してOpenStreetMapや本リポジトリに入れない。ライセンス上の問題になるため。
- OpenStreetMapのデータを使うときは出典表示（© OpenStreetMap contributors）を付ける。OSMはオープンデータだが、改変・派生データの配布には同一ライセンス条件がある。詳細は公式のCopyright and Licenseページを確認すること。
- 位置の精度と確認方法（GPS、現地写真、OSM上の既存オブジェクトとの照合など）と確認日を、`places.csv` の備考に残す。
- 未確認の対象は座標を空欄のままにし、推測で点を打たない。

## 対象（初期）

田中中隊之碑、中国人殉難者之碑、栗田中隊慰霊塔、拓友之碑（横山中隊）、伊藤中隊之碑、岐阜・杭州友好盟約記念碑、「中日両国人民世世代代友好下去」の碑、友堂千里記念植樹の碑、日中友好庭園（杭州門・西湖を模した池）。

## 出典

- OpenStreetMap「About」参照2026-12-29。https://www.openstreetmap.org/about/eng
