---
title: "レシートをブラウザ内だけで経費CSVにする — Receipt2CSVのパース規則・端末内OCR・ライセンス検証の設計メモ"
emoji: "🧾"
type: "tech"
topics: ["javascript", "ocr", "csv", "privacy", "webdev"]
published: true
---

経費精算のためにレシートをクラウドOCRに送るのは、領収書という個人情報を他人のサーバーに預ける行為です。個人開発で、貼り付けた行も写真もブラウザ内だけで処理して経費CSVを出す **Receipt2CSV** を作りました。

この記事では、機能の紹介ではなく、**パース規則・端末内OCRの流れ・ライセンスの持ち方**という実装まわりの判断と、実際に動かして分かった弱点だけを書きます。

Receipt2CSV：https://ellootools.com/receipt2csv/?utm_source=zenn&utm_medium=article&utm_campaign=r2c_impl_ja_20270102

## 全体の構成

入力は2つです。

- **テキスト行の貼り付け** — 1行が1レシート（またはカード明細の1行）
- **写真** — JPG / PNG / WebP を1枚ずつ。端末内でOCR

出力は `Date, Vendor, Amount, Currency, Category, Tax, Flags` の7列CSVです。書き出し形式は標準CSVのほか、QuickBooks風（Date, Description, Amount）、Xero風、行項目CSVの4種類。

サーバーにファイルを送るAPIは作りません。処理はすべてタブの中で完結し、貼った行も写真もアップロードされません。

## テキスト行のパース規則

画面の説明に書かれている規則を整理すると、次のとおりです。

| 項目 | 規則 |
|---|---|
| Date | `2026-12-14`、`12/14`、`14.12.2026`、`Dec 14` を認識 |
| Amount | 行の**最後の数字**を合計とみなす。末尾・先頭のマイナス、または `(12.00)` は負（返金） |
| Vendor | 日付と金額を取り除いた残り |
| Category | キーワード規則（meals / travel / software / office / marketing / fees / utilities / repairs / other の9種） |
| Duplicate | 同じ Date + Vendor + Amount が2回出てきたら `duplicate` フラグ |
| Tax | 行に `VAT` や `tax` の数字があれば Tax 列へ。なければ空欄（推測しない） |
| Currency | `€` `£` `$` の記号があれば保持 |

### 規則をコードに書き起こす（再現例）

以下は上の仕様を読み取って私が書き起こした**再現例**で、製品のコードそのものではありません。雰囲気を掴むための最小限のコードです。

```js
const DATE_RE = /(\d{4}[-/]\d{1,2}[-/]\d{1,2}|\d{1,2}\.\d{1,2}\.\d{4}|\d{1,2}\/\d{1,2}|(?:Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec)[a-z]*\.?\s+\d{1,2})/i;
const NUM_RE  = /\(?(-?\d[\d,]*(?:\.\d+)?)\)?/g;

function parseLine(line) {
  const dm = line.match(DATE_RE);
  const rest = dm ? line.replace(dm[0], ' ') : line;

  // 行の最後の数字を金額とみなす
  const nums = rest.match(/-?\(?\d[\d,]*(?:\.\d+)?\)?/g) || [];
  const raw = nums[nums.length - 1] || '';
  const negative = raw.startsWith('-') || /^\(.*\)$/.test(raw);   // (12.00) も負
  const amount = Math.abs(parseFloat(raw.replace(/[()\-]/g, '').replace(/,/g, ''))) * (negative ? -1 : 1);

  // 日付と金額を除いた残りが店名
  const vendor = rest.replace(raw, '').replace(/\b(VAT|tax|refund)\b.*$/i, '').trim().replace(/\s+/g, ' ');
  return { date: dm ? dm[0] : null, vendor, amount, refund: negative };
}
```

## 端末内OCRの流れ

写真を入れたときは、次の順で処理します（画面の説明とUIから確認できる範囲）。

1. **前処理（canvas）** — 回転（⟲ / ⟳）、最大±6°の傾き自動補正、コントラスト補正。補正の選択肢は「Auto / Grayscale + contrast / Black & white (Otsu) / Original (no enhance)」
2. **文字認識** — tesseract.js（WASM）をこのサイトから配信して使う。画像は端末の外に出ない
3. **後処理** — 店名・日付・小計・税・合計・行項目にパースし、候補チップを1クリックで確定

限界も画面に明記されています。得意なのは**印字された英語のレシート**で、手書き・かすれ・しわ・曲がり・強く傾いた写真は誤読します。フラグの立った項目を確認して、1クリックで直す前提です。

## 無料枠と、メールアドレスの扱い

- 無料のオンスクリーンプレビューは1日3回まで。登録もカードも不要
- メールアドレスを1回入れると、その日は20回追加
- メールは early-access リスト（Google フォーム）に追加されるだけで、貼ったデータや写真は送られない

ここは実際に触って分かった注意点があります。**「Load sample」ボタンを押しただけで、無料枠を1回消費しました**（画面表示が「2 of 3」に変化）。試すときは、サンプルから入るのがもったいない場合があります。

## ライセンスキーの持ち方

- 決済は Polar。購入後、ライセンスキーがメールで届く
- キーの接頭辞は `R2C`（Founder Lifetime / Pro）と `R2S`（Single-Batch Pass）
- キーは**このブラウザから Polar の license API に照会して検証**し、localStorage にだけ保存。自前のサーバーには送らない
- `R2C` は1つのキーで**2端末まで**（Polar 側で強制）。3台目は「2-device limit reached」と出る。旧端末で「Remove from this device」を押すと枠が空く
- `R2S` は1端末・30行まで1バッチ・CSV書き出し1回

つまり、サーバー側で持つのは「キーと端末の対応」だけで、経費データはどこにも保存されません。

## 実際に動かした結果

### サンプル6行（2027-01-02 実行）

入力:

```
2026-12-14 Starbucks 4.50
12/13 Uber trip 23.40
2026-12-12 Shell Gas Station 60.00
2026-12-11 Amazon Web Services 12.00
12/10 Office Depot -8.50 refund
Dec 9 Delta Air Lines 184.20
```

出力:

```
Date,Vendor,Amount,Currency,Category,Tax,Flags
2026-12-14,Starbucks,4.50,USD,Meals,,
2027-12-13,Uber trip,23.40,USD,Travel,,no year
2026-12-12,Shell Gas Station,60.00,USD,Travel,,
2026-12-11,Amazon Web Services,12.00,USD,Software,,
2027-12-10,Office Depot,-8.50,USD,Office,,no year; refund
2027-12-09,Delta Air Lines,184.20,USD,Travel,,no year
```

集計は「6行・合計 275.60ドル・返金 1件・カテゴリ4種（Meals 1 / Travel 3 / Software 1 / Office 1）」。

- 年がない日付は**実行した年**で補われ、`no year` フラグが付く
- `refund` を含む行・マイナス金額は負のまま残り、`refund` フラグが付く
- 分類はキーワード規則どおり（Starbucks→Meals、Uber / Shell / Delta→Travel、AWS→Software、Office Depot→Office）

### 日本語のレシート行を入れると（同日）

入力:

```
2027/01/02 セブン-イレブン 1,280円
2027-01-02 スターバックス 550
2027-01-02 Amazon 12.00 VAT 2.00
2027-01-02 IKEA €19.99
```

出力:

```
2027-01-02,セブン-イレブン 円,1280.00,USD,Other,,
2027-01-02,スターバックス,550.00,USD,Other,,
2027-01-02,Amazon,12.00,USD,Office,2.00,
2027-01-02,IKEA,19.99,EUR,Other,,
```

分かったこと:

- `2027/01/02` のスラッシュ区切りも日付として認識される
- `VAT 2.00` は Tax 列に入る。書いていない行は空欄のまま
- `€` は EUR として保持される
- **円記号と「円」は通貨として認識されず、Currency は USD のまま**。`円` の文字は店名に残る
- 日本語の店名は分類できず `Other`
- 合計は通貨をまたいでそのまま足される（4行で `$1861.99`）

### 実測から見えた弱点

| 弱点 | 内容 |
|---|---|
| 年またぎ | 年なしの日付は実行年で補完される。12月の明細を1月に処理すると1年ずれる |
| 円 | 通貨記号は `€` `£` `$` のみ。円建ての明細は USD 扱いになる |
| 通貨混在の合計 | 通貨をまたいで単純合計される |
| 日本語の分類 | 店名が日本語だとキーワードに当たらず `Other` |
| OCRの対象 | 印字された英語のレシート向け。手書き・しわ・強い傾きは誤読し得る |

## 設計上の割り切り

- 会計ソフトとの自動同期はしない。CSVを書き出して自分で取り込む（QuickBooks風・Xero風の列に合わせたCSVは出す）
- 受信箱からの取り込み、郵送スキャンはない
- 税額は推測しない。`VAT` / `tax` の記載がある行だ〡 Tax 列に入わる
- 返金はダウンロード後は不可。不具合は24陓間以内に無償で修正・再送か
- 価格（2027-01-02 時点の表示）: 無料プレビュー 1日3回 / Single-Batch Pass 9ドル / Founder Lifetime 49トル（2端末） / Pro 月19ドル

## まとめ

「英語表記の明細を貼れば、分類つきのCSVがその場で出る」。役割をそこに絞ったぶん、サーバーに預けずに完結する作りにできました。逆に、日本語のレシートや円建ての処理を期待すると物足りないはずです。無料プレビューは1日3回・登録不要なので、まず手元の明細で試してから判断してください。

- Receipt2CSV：https://ellootools.com/receipt2csv/?utm_source=zenn&utm_medium=article&utm_campaign=r2c_impl_ja_20270102
- 無料ブラウザツール一覧（日本語）：https://ellootools.com/ja/tools/?utm_source=zenn&utm_medium=article&utm_campaign=r2c_impl_ja_20270102
