# データモデル

> URIAGE のデータ構造（現状）をまとめたドキュメントです。
> 対象ブランチ: `feat/ogp`（= `main`, commit `7bd0010`）時点のコード

## 全体像

URIAGE のデータはすべて端末内に保存されます。保存先は次の 2 つです。

| 保存先 | 用途 | 定義場所 |
|---|---|---|
| **SwiftData** | 販売記録・資材・送料プリセット | `URIAGE/Models/*.swift` |
| **UserDefaults**（`@AppStorage`） | 手数料率などのアプリ設定 | `URIAGE/AppSettings.swift` |

SwiftData のモデルコンテナは `URIAGEApp.swift` で 1 つだけ作成し、3 つのモデルを登録しています。

```swift
.modelContainer(for: [SoldItem.self, SupplyItem.self, ShippingPreset.self])
```

- `ModelConfiguration` はデフォルト（CloudKit 同期なし、端末ローカルのみ）
- `VersionedSchema` / `SchemaMigrationPlan` は未定義（スキーマ変更は SwiftData の自動（軽量）マイグレーションに任せている）

---

## ER 図

```mermaid
erDiagram
    SoldItem {
        UUID     id                      "識別子（unique 制約なし）"
        String   title                   "商品名"
        Decimal  salePrice               "販売価格"
        Int      quantity                "数量（default 1）"
        Decimal  purchaseCost            "原価・仕入れ値"
        Decimal  shippingCost            "送料"
        Decimal  platformFee             "販売手数料"
        Decimal  packagingCost           "梱包費"
        Decimal  inventoryPackagingCost  "在庫資材から充当した梱包費（default 0）"
        Decimal  otherCosts              "その他費用"
        Date     soldAt                  "販売日"
        String   tags                    "タグ（Optional・カンマ区切り）"
        String   memo                    "メモ（Optional）"
        String   sourceURL               "メルカリ商品URL（Optional）"
    }

    SupplyItem {
        UUID     id                 "識別子（unique 制約なし）"
        String   name               "資材名"
        String   type               "種類（梱包材 / 切手・送料 / その他）"
        Decimal  totalCost          "購入総額"
        Int      quantity           "購入数量"
        Int      remainingQuantity  "残数量"
        Date     purchaseDate       "購入日"
        String   notes              "メモ（Optional）"
    }

    ShippingPreset {
        String   title      "プリセット名"
        Decimal  length     "長さ（cm）"
        Decimal  width      "幅（cm）"
        Decimal  height     "高さ（cm）"
        Decimal  weight     "重さ（g）"
        Date     createdAt  "作成日時（並び順に使用）"
    }
```

**3 つのモデルの間に `@Relationship`（外部キー）はありません。** それぞれ独立したテーブルです。

ただし `SoldItem` と `SupplyItem` はレポートの集計時に**期間で結び付けられます**（`soldAt` と `purchaseDate` が同じ期間に入るものを合算）。詳しくは「[集計のデータフロー](#集計のデータフロー)」を参照してください。

```mermaid
flowchart LR
    SoldItem -- "soldAt が期間内" --> P["集計期間<br>（月・年・全期間）"]
    SupplyItem -- "purchaseDate が期間内" --> P
```

---

## エンティティ定義

### SoldItem（販売記録）

`URIAGE/Models/SoldItem.swift`

1 件の販売を表すモデルです。

#### 保存プロパティ

| プロパティ | 型 | Optional | デフォルト | 説明 |
|---|---|---|---|---|
| `id` | `UUID` | – | `UUID()` | 識別子 |
| `title` | `String` | – | – | 商品名 |
| `salePrice` | `Decimal` | – | – | 販売価格 |
| `quantity` | `Int` | – | `1` | 数量 |
| `purchaseCost` | `Decimal` | – | `0` | 原価 |
| `shippingCost` | `Decimal` | – | `0` | 送料 |
| `platformFee` | `Decimal` | – | `0` | 販売手数料 |
| `packagingCost` | `Decimal` | – | `0` | 梱包費 |
| `inventoryPackagingCost` | `Decimal` | – | `0` | 梱包費のうち、在庫資材から充当した分 |
| `otherCosts` | `Decimal` | – | `0` | その他費用 |
| `soldAt` | `Date` | – | `Date()` | 販売日 |
| `tags` | `String` | ✓ | `nil` | タグ（カンマ区切りの文字列） |
| `memo` | `String` | ✓ | `nil` | メモ |
| `sourceURL` | `String` | ✓ | `nil` | メルカリ商品URL（保存時に `https://jp.mercari.com/item/m…` の形に正規化） |

#### 計算プロパティ（保存しない）

| プロパティ | 計算式 |
|---|---|
| `netIncome` | `salePrice − platformFee − shippingCost` |
| `totalCost` | `purchaseCost + shippingCost + platformFee + packagingCost + otherCosts` |
| `profit` | `salePrice − totalCost` |
| `profitRate` | `profit ÷ salePrice`（`salePrice` が 0 のときは `nil`） |
| `directPackagingCost` | `max(packagingCost − inventoryPackagingCost, 0)` |

`totalCost` / `profit` / `profitRate` の計算は `ProfitCalculator`（`Models/ProfitCalculator.swift`）にまとめています。

#### 現状の書き込み仕様

販売記録フォーム（`SoldItemFormView`）から保存するときの値は次のとおりです。

| プロパティ | 保存される値 |
|---|---|
| `title`, `salePrice`, `purchaseCost`, `shippingCost`, `platformFee`, `soldAt`, `sourceURL` | フォームの入力値 |
| `quantity` | 常に `1` |
| `packagingCost`, `inventoryPackagingCost`, `otherCosts` | 常に `0` |
| `tags`, `memo` | フォームに入力欄がなく、更新されない |

`platformFee` の初期値は「販売価格 × 手数料率（`defaultMercariFeeRate`）」を四捨五入した値です。`shippingCost` は送料計算画面で選んだ配送方法の料金を入れることもできます。

---

### SupplyItem（資材）

`URIAGE/Models/SupplyItem.swift`

梱包材や切手など、まとめて購入した資材を表すモデルです。

#### 保存プロパティ

| プロパティ | 型 | Optional | デフォルト | 説明 |
|---|---|---|---|---|
| `id` | `UUID` | – | `UUID()` | 識別子 |
| `name` | `String` | – | – | 資材名 |
| `type` | `String` | – | `"梱包材"` | 種類（下表） |
| `totalCost` | `Decimal` | – | – | 購入総額（＝ 単価 × 数量） |
| `quantity` | `Int` | – | – | 購入数量 |
| `remainingQuantity` | `Int` | – | `0` | 残数量 |
| `purchaseDate` | `Date` | – | `Date()` | 購入日 |
| `notes` | `String` | ✓ | `nil` | メモ |

#### 計算プロパティ（保存しない）

| プロパティ | 計算式 |
|---|---|
| `unitCost` | `totalCost ÷ quantity`（`quantity` が 0 以下なら 0） |
| `displayType` | `type` の表示名（下表の旧値を新しい表示名に読み替え） |

#### `type` の値（`SupplyItemType`）

`type` は enum ではなく `String` で保存しています。

| 現在の値 | 読み替える旧値 |
|---|---|
| `梱包材` | `包装材料` |
| `切手・送料` | `邮票或邮资` |
| `その他` | `其他` |

#### 現状の書き込み仕様

- フォームでは「単価」と「数量」を入力し、`totalCost = 単価 × 数量` として保存します
- 新規作成時・編集時ともに `remainingQuantity` には `quantity` と同じ値を入れます。販売時に残数量を減らす処理はありません

---

### ShippingPreset（送料計算用のサイズプリセット）

`URIAGE/Models/ShippingPreset.swift`

送料計算画面で使う、よく使う荷物のサイズ・重さのプリセットです。

#### 保存プロパティ

| プロパティ | 型 | Optional | 説明 |
|---|---|---|---|
| `title` | `String` | – | プリセット名 |
| `length` | `Decimal` | – | 長さ（cm） |
| `width` | `Decimal` | – | 幅（cm） |
| `height` | `Decimal` | – | 高さ（cm） |
| `weight` | `Decimal` | – | 重さ（g） |
| `createdAt` | `Date` | – | 作成日時（`init` 時に `Date()`）。一覧の並び順に使用 |

- 独自の `id` プロパティは持たず、SwiftData の `persistentModelID` で識別します
- 計算プロパティ `subtitle`：`"長さ x 幅 x 高さ / 重さg"` の表示用文字列

#### 初期データ

`seedDefaultPresets` で次の 4 件を登録します。送料計算画面を開いたときにプリセットが 0 件の場合と、プリセット管理画面の「デフォルトを復元」ボタンから呼ばれます。

| title | 長さ | 幅 | 高さ | 重さ |
|---|---|---|---|---|
| A4・薄手 | 30 | 21 | 2 | 150 |
| A5・薄手 | 21 | 15 | 2 | 80 |
| 60サイズ | 30 | 20 | 10 | 1500 |
| 80サイズ | 40 | 25 | 15 | 3000 |

---

## アプリ設定（UserDefaults）

`URIAGE/AppSettings.swift` の `AppSettingsKey` / `AppDefaults` で定義しています。

| キー | 型 | デフォルト | 参照箇所 |
|---|---|---|---|
| `currencyCode` | `String` | `"JPY"` | 金額表示を行う各画面 |
| `defaultMercariFeeRate` | `Double` | `0.10` | `SoldItemFormView`（手数料の自動計算） |
| `defaultShippingCost` | `Double` | `0.0` | `SoldItemFormView`（送料の初期値） |
| `defaultPackagingCost` | `Double` | `0.0` | キーの定義のみで、参照箇所なし |

いずれも `@AppStorage` で読み込んでいます。現状、これらの値を変更する設定画面はないため、実際には常にデフォルト値が使われます。

---

## 集計のデータフロー

SwiftData のモデルはメインスレッドでしか扱えません。そのためレポートでは、集計に必要な値だけを値型（`Sendable`）にコピーし、バックグラウンドで集計しています（`Models/ReportInput.swift`）。

```mermaid
flowchart LR
    subgraph SwiftData["SwiftData（メインスレッド）"]
        SI[SoldItem]
        SU[SupplyItem]
    end

    subgraph Value["値型（バックグラウンドで集計）"]
        SR["SoldRecord<br>id / title / soldAt / salePrice<br>profit / directPackagingCost"]
        SPR["SupplyRecord<br>purchaseDate / totalCost"]
        RI[ReportInput]
    end

    SI --> SR
    SU --> SPR
    SR --> RI
    SPR --> RI
    RI --> MR[MonthlyReport]
    RI --> YR[YearlyReport]
    RI --> AR[AllTimeReport]
    RI --> TP["ReportTrendPoint<br>（推移グラフ）"]
```

### 期間ごとの集計ルール（`SupplyCostCalculator`）

期間は `start <= 日付 < end` で判定します。

| 指標 | 計算方法 |
|---|---|
| 売上 | 期間内に販売した `SoldItem` の `salePrice` の合計 |
| 資材費 | 期間内に購入した `SupplyItem` の `totalCost` の合計 ＋ 期間内の `SoldItem` の `directPackagingCost` の合計 |
| 利益 | 期間内の `SoldItem` の `profit` の合計 − 期間内に購入した `SupplyItem` の `totalCost` の合計 |

資材費は「使ったとき」ではなく「**購入した月**」の費用として計上されます。

---

## 保存しないデータ

### メルカリ商品情報の取得結果（`MercariItemImportResult`）

`URIAGE/Models/MercariItemImporter.swift`

商品URLまたは商品ID（`m` ＋ 6 桁以上の数字）から商品ページを取得し、HTML から商品名と価格を取り出します。結果は保存せず、販売記録フォームの初期値として使います。

| プロパティ | 型 | 説明 | 保存先 |
|---|---|---|---|
| `itemID` | `String` | 商品ID | 保存しない |
| `url` | `URL` | 正規化した商品URL | `SoldItem.sourceURL` |
| `title` | `String?` | 商品名（`og:title` → `__NEXT_DATA__` → JSON-LD の順に探す） | `SoldItem.title` の初期値 |
| `price` | `Decimal?` | 価格（`product:price:amount` → `__NEXT_DATA__` → JSON-LD → 説明文の順に探す） | `SoldItem.salePrice` の初期値 |

### 送料計算（`ShippingCalculator`）

`URIAGE/Models/ShippingCalculator.swift`

配送方法（`ShippingMethod`、ネコポス・ゆうパケット・宅急便など 29 種類）と料金はコード内の定数として持っています。荷物のサイズ・重さから使える配送方法と料金（`ShippingOption`）を計算しますが、計算結果は保存しません。
