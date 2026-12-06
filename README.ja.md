# STX Spatial Plugin for MySQL

MySQL に不足している空間関数を追加するプラグインです。[Boost.Geometry](https://www.boost.org/doc/libs/release/libs/geometry/) と [GEOS](https://libgeos.org/) を利用して実装しています。
とりあえず粗々でも実装関数を増やし、その後にしっかりとテスト、修正をしていく方針です。
キャッチコピーは「ないよりもあるほうがいい」。

距離クエリ、空間関係判定（DE-9IM）、座標変換、入出力フォーマット変換などの GIS 関数を提供します。Cartesian（投影座標系（UTM等）を含む平面直交座標系）と Geographic（WGS84 等の地理座標系）の両方に対応しています。

各関数の動作確認状況や既知の制限事項については [CHECKLIST.md](CHECKLIST.md) を参照してください。

## 関数一覧（65関数）

### 空間計測・述語

| 関数 | 説明 |
|---|---|
| `STX_Perimeter(geom)` | Polygon/MultiPolygon の周長 |
| `STX_CoveredBy(g1, g2)` | g1 が g2 に覆われているか判定 |
| `STX_Covers(g1, g2)` | g1 が g2 を覆っているか判定 |
| `STX_Dwithin(g1, g2, dist)` | 2つのジオメトリ間の距離が閾値以内か判定 |
| `STX_Azimuth(p1, p2)` | p1 から p2 への方位角（ラジアン、北から時計回り） |
| `STX_Angle(p1, p2, p3)` | p2 における p1-p2-p3 の角度 |
| `STX_Relate(g1, g2)` | DE-9IM 関係行列を返す |
| `STX_RelateMatch(g1, g2, pattern)` | DE-9IM パターンマッチ判定 |
| `STX_NPoints(geom)` | 全頂点数を返す（全ジオメトリ型対応） |
| `STX_IsRing(linestring)` | LineString がリング（閉環・非自己交差）か判定 |

### ジオメトリ処理

| 関数 | 説明 |
|---|---|
| `STX_Project(point, dist, azimuth)` | 指定距離・方位角で点を投影 |
| `STX_LineLocatePoint(line, point)` | ライン上の最近接点の位置（0.0〜1.0） |
| `STX_LineSubstring(line, start, end)` | ラインの一部を抽出 |
| `STX_ClosestPoint(geom1, geom2)` | geom1上のgeom2に最も近い点を返す |
| `STX_ShortestLine(g1, g2)` | 2つのジオメトリ間の最短線分を返す |
| `STX_PointonSurface(geom)` | ポリゴン内部の点を返す |
| `STX_Points(geom)` | 全頂点を MultiPoint として抽出 |
| `STX_MakePoint(coord1, coord2 [, srid])` | 座標から POINT を構築（軸順序は SRS 定義に従う） |
| `STX_MakeLine(p1, p2)` / `STX_MakeLine(multipoint)` | Point群から LineString を構築 |
| `STX_MakePolygon(ring [, inner_rings])` | LineString から Polygon を構築 |
| `STX_GeneratePoints(geom, n [, seed])` | ポリゴン内のランダム点を生成 |
| `STX_MinimumBoundingCircle(geom [, segs])` | 最小外接円（Polygon として返却） |
| `STX_SquareGrid(size, geom)` | バウンディングボックスを覆う矩形グリッド |
| `STX_HexGrid(size, geom)` | バウンディングボックスを覆う六角形グリッド |
| `STX_Buffer(geom, dist [, strategy...])` | バッファ（地理座標でも全ジオメトリ型対応・測地線計算、距離はメートル） |
| `STX_Buffer_Strategy(name [, value])` | `STX_Buffer` 用ストラテジ値（`ST_Buffer_Strategy` とバイト互換） |
| `STX_Envelope(geom)` | 最小外接矩形（地理座標でもエラーにしない。頂点の最小・最大で、地球の曲面は考慮しない） |

### 座標変換

| 関数 | 説明 |
|---|---|
| `STX_Translate(geom, dx, dy)` | ジオメトリを平行移動 |
| `STX_Translate_latlon(geom, dlat, dlon)` | 緯度経度順で平行移動（Geographic専用）（独自実装） |
| `STX_Scale(geom, sx, sy [, center])` | ジオメトリを拡大・縮小（基準点指定可） |
| `STX_Rotate(geom, angle [, center])` | ジオメトリを回転（原点または指定中心） |
| `STX_Affine(geom, a, b, d, e, xoff, yoff)` | 一般2Dアフィン変換 |
| `STX_Reverse(geom)` | 頂点の順序を反転 |
| `STX_SnapToGrid(geom, size [, size_y])` | 座標をグリッドにスナップ |
| `STX_RemoveRepeatedPoints(geom [, tol])` | 連続する重複頂点を除去 |
| `STX_Segmentize(geom, max_length)` | 長い辺を分割（頂点追加） |

### GEOS ベース関数

| 関数 | 説明 |
|---|---|
| `STX_MakeValid(geom)` | 不正ジオメトリの修復 |
| `STX_LineMerge(geom)` | 接続する LineString の結合 |
| `STX_Voronoi(geom [, tolerance [, envelope]])` | ボロノイ図 |
| `STX_Delaunay(geom [, tolerance [, edges_only]])` | ドロネー三角形分割 |
| `STX_OffsetCurve(geom, dist [, quad_segs [, join [, mitre]]])` | ラインの平行オフセット |
| `STX_ConcaveHull(geom, ratio [, allow_holes])` | 凹包 |
| `STX_Snap(g1, g2, tolerance)` | 頂点を別ジオメトリにスナップ |
| `STX_Polygonize(geom)` | ラインワークからポリゴン構築 |
| `STX_BuildArea(geom)` | ラインワークから面構築（内部リングは穴） |
| `STX_SharedPaths(g1, g2)` | 2つの線形ジオメトリの共有パス抽出 |
| `STX_Node(geom)` | ラインのノード化（交差点で分割） |
| `STX_SimplifyPreserveTopology(geom, tol)` | トポロジ保持簡略化 |
| `STX_UnaryUnion(geom)` | ジオメトリ構成要素の Union |
| `STX_ClipByRect(geom, xmin, ymin, xmax, ymax)` | 矩形による高速クリッピング |
| `STX_ReducePrecision(geom, gridsize)` | 精度削減（妥当性保証付き） |
| `STX_MaximumInscribedCircle(geom, tolerance)` | 最大内接円 |
| `STX_MinimumWidth(geom)` | ジオメトリの最小幅 |
| `STX_SimplifyPolygonHull(geom, frac [, is_outer])` | ポリゴン Hull 簡略化 |
| `STX_ConcaveHullOfPolygons(geom, ratio [, holes])` | ポリゴン集合の凹包 |

### 入出力フォーマット変換

| 関数 | 説明 |
|---|---|
| `STX_AsEncodedPolyline(geom [, prec])` | Google Encoded Polyline に変換 |
| `STX_LineFromEncodedPolyline(text [, srid [, prec]])` | Encoded Polyline から LineString を構築 |
| `STX_AsSvg(geom [, rel [, prec]])` | SVG パスデータに変換 |
| `STX_AsKml(geom [, prec])` | KML に変換 |
| `STX_AsEwkt(geom)` | EWKT（Extended WKT）に変換 |
| `STX_GeomFromEwkt(text)` | EWKT からジオメトリを構築 |

### 座標ユーティリティ

| 関数 | 説明 |
|---|---|
| `STX_dms2deg(d, m, s)` | 度分秒→十進度変換(独自実装) |
| `STX_deg2dms_deg(d)` | 十進度→度の部分(独自実装) |
| `STX_deg2dms_min(d)` | 十進度→分の部分(独自実装) |
| `STX_deg2dms_sec(d)` | 十進度→秒の部分(独自実装) |

詳細は [関数リファレンス](plugins/spatial_plugin/docs/function_reference.md) を参照してください。

## 動作要件

デーモンプラグインは MySQL のバージョン（patch レベルまで）に厳密に紐づくため、
MySQL 1バージョンにつき専用の `.so` が必要です。プラグインの各リリースでは、
以下の各トラックの最新版向けバイナリを提供します：

- **LTS**: MySQL 9.7.x および MySQL 8.4.x（8.4 はプラグイン v0.4.0 から）
- **Innovation**: 2026年7月から始まる暦ベース版
  （26.7 → 26.10 → 27.1 → …、四半期リリース）
- それより古い patch 版: その時点で最新だったプラグインリリースのバイナリをご利用ください
- **MySQL 9.6** サポートはプラグイン **v0.2.0** をもって終了 — 9.6 環境の方は v0.2.0 をご利用ください

ソースからビルドする場合: MySQL ソースツリー（ヘッダ + Boost）、C++17 対応の g++、
MySQL バイナリインストール（プラグインディレクトリを使用）。マルチバージョンの
リリースビルドは Docker を利用します（[ビルド](#ビルド) 参照）。

## ディレクトリ構成

```
├── mysql-buildkits/           # MySQL バージョンごとのソース + libmysqlservices.a キット（自動生成）
│   ├── boost_1_87_0/          #   共有 Boost ディレクトリ（初回抽出時に配置）
│   ├── 9.7.2/                 #   1バージョンあたり約300MB（source tree から mysql-test/ を除外、compiled libmysqlservices.a 込み）
│   └── 26.7.0/
├── build-artifacts/           # docker-build.sh が生成する版別の .so
│   └── 26.7.0/spatial_plugin-mysql-26.7.0-glibc-{2.34,2.39}.so
├── mysql-<DEV_VER>/           # ネイティブ開発用インストール（MySQL バイナリ）。
├── mysql-<DEV_VER>.source/    #   現在のデフォルト dev は 9.7.0（旧命名: mysql970/）。
│                              #   `make DEV_MYSQL_VER=X.Y.Z` で切り替え可能
└── plugins/
    ├── gis_lib/               # 共有 GIS ライブラリ（WKB パーサー、型定義）
    └── spatial_plugin/        # プラグインソース
        ├── spatial_plugin.cc
        ├── plugin_version.h
        ├── Makefile
        ├── extract-buildkit.sh
        ├── docker-build.sh
        ├── docker-test.sh
        ├── test.sql
        └── docs/function_reference.md
```

`mysql-buildkits/`、`build-artifacts/`、および `mysql-<version>*/` の dev インストールは
リポジトリには含まれていません。必要な MySQL ソースの取得は自動化されています
（`extract-buildkit.sh` が [MySQL Downloads](https://dev.mysql.com/downloads/mysql/) から
初回のみ tarball をダウンロードしてキャッシュします）。

## ビルド済みバイナリ

MySQL バージョンごとに glibc 2種類のバイナリを提供します：

| ファイル名パターン | ビルド環境 | 必要な glibc | 対象プラットフォーム |
|---|---|---|---|
| `spatial_plugin-mysql-<VER>-glibc-2.39.so` | Ubuntu 24.04 (glibc 2.39) | glibc 2.38 以上 | Ubuntu 24.04 以降、Debian 13 以降、Fedora 39 以降 |
| `spatial_plugin-mysql-<VER>-glibc-2.34.so` | Oracle Linux 9 (glibc 2.34) | glibc 2.32 以上 | OL9、RHEL 9、AlmaLinux/Rocky 9、Ubuntu 22.04 以降 |

対応済み MySQL バージョンの一覧は [Releases ページ](https://github.com/sakaik/mysql-spatial-plugin/releases)
を参照してください。各 `.so` は `SHOW STATUS LIKE 'spatial_plugin_built_for'`
でビルド対象の MySQL バージョンを申告し、稼働中の MySQL と一致しない場合は
`INSTALL PLUGIN` が失敗します。

MySQL バージョンとシステムの glibc に合致するバイナリを選び（`ldd --version` で確認。
glibc の低いバイナリは新しいシステムでも動作します）、そのまま MySQL の plugin
ディレクトリにコピーしてファイル名で読み込みます：

```sql
INSTALL PLUGIN spatial_plugin SONAME 'spatial_plugin-mysql-26.7.0-glibc-2.34.so';

-- .so とサーバのバージョン整合性を確認：
SHOW STATUS LIKE 'spatial_plugin_%';
```

**v0.3.0 の旧命名アセット** — MySQL バージョンを含まない
`spatial_plugin-glibc-2.39.so` / `spatial_plugin-glibc-2.34.so` は **MySQL 9.7.0** 専用の
初回ビルドです。新しい MySQL 版はバージョン付きの名前で公開されます。
MySQL 9.6 環境の方は プラグイン v0.2.0 のままご利用ください。

## ビルド

ネイティブ開発ビルド（同階層の `mysql-<DEV_MYSQL_VER>/` に対してコンパイル）：

```bash
cd plugins/spatial_plugin
make            # DEV_MYSQL_VER (デフォルト 9.7.0) を対象に spatial_plugin.so をコンパイル
make install    # .so を MySQL プラグインディレクトリにコピー

# 別バージョンのネイティブ MySQL に対してビルド：
make DEV_MYSQL_VER=26.7.0
```

`DEV_MYSQL_VER` はデフォルト `9.7.0`。Makefile はまず `../../mysql-<DEV_MYSQL_VER>/`
を探し、なければ旧命名（9.7.0 なら `mysql970/`）にフォールバックします。
`local.mk` で `DEV_MYSQL_VER` や `MYSQL_BINARY` / `MYSQL_SOURCE` を上書き可能。

Docker による対応バージョン別リリースビルド：

```bash
cd plugins/spatial_plugin
make build-mysql   MYSQL_VER=26.7.0   # buildkit 抽出 → glibc 2種でビルド → test.sql 実行
make release-mysql MYSQL_VER=26.7.0   # 生成された .so を現行 GitHub Release にアップロード（--clobber なし）
```

`extract-buildkit.sh` は指定 MySQL 版の buildkit が未整備の場合、初回のみ MySQL の
ソース tarball をダウンロードして必要な成果物を抽出します（約5分、`mysql-buildkits/.cache/`
にキャッシュ）。以降の `make build-mysql` では抽出処理はスキップされます。

## インストール

MySQL の plugin ディレクトリに置いたファイル名で load します：

```sql
-- ビルド済みバイナリを使う場合（推奨）: ファイル名に MySQL バージョン + glibc floor が入っている
INSTALL PLUGIN spatial_plugin SONAME 'spatial_plugin-mysql-26.7.0-glibc-2.34.so';

-- ネイティブビルド（make install）の成果物を使う場合：
INSTALL PLUGIN spatial_plugin SONAME 'spatial_plugin.so';
```

全65関数が自動的に登録されます。個別の `CREATE FUNCTION` は不要です。

```sql
-- 確認 — spatial_plugin_built_for に .so のビルド対象 MySQL バージョンが表示される
SELECT * FROM performance_schema.user_defined_functions WHERE UDF_NAME LIKE 'stx_%';
SHOW STATUS LIKE 'spatial_plugin_%';
```

## 使用例

```sql
-- ポリゴンの周長（Geographic、結果はメートル）
SELECT STX_Perimeter(ST_GeomFromText('POLYGON((139 35,140 35,140 36,139 36,139 35))', 4326));

-- 2点間の距離が 1km 以内か？
SELECT STX_Dwithin(
    ST_GeomFromText('POINT(139.7 35.7)', 4326),
    ST_GeomFromText('POINT(139.71 35.71)', 4326),
    1000
);

-- ポリゴンを重心を中心に 45 度回転
SELECT STX_Rotate(
    ST_GeomFromText('POLYGON((0 0,10 0,10 10,0 10,0 0))'),
    PI()/4,
    ST_GeomFromText('POINT(5 5)')
);

-- DE-9IM 空間関係
SELECT STX_Relate(
    ST_GeomFromText('POINT(5 5)'),
    ST_GeomFromText('POLYGON((0 0,10 0,10 10,0 10,0 0))')
);

-- KML に変換
SELECT STX_Askml(ST_GeomFromText('POINT(35.6 139.7)', 4326));
-- <Point><coordinates>139.7,35.6</coordinates></Point>

-- EWKT のラウンドトリップ
SELECT ST_AsText(STX_Geomfromewkt('SRID=4326;POINT(139.7 35.6)'));
-- POINT(35.6 139.7)
```

### 戻り値の型について

ジオメトリを返す関数は MySQL UDF の制約により `STRING_RESULT` を使用しています。
バイナリデータの中身は正しいジオメトリ形式（SRID + WKB）であり、他の空間関数にそのまま渡せます：

```sql
SELECT ST_AsText(STX_Translate(ST_GeomFromText('POINT(1 2)'), 10, 20));
-- POINT(11 22)
```

## テスト

```bash
make test       # テストスイートを実行（462テスト）
```

## ライセンス

[GNU General Public License v2.0](LICENSE)
