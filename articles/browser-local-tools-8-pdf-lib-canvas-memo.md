---
title: ファイルをサーバーに送らないブラウザ内処理ツールを8つ公開した — pdf-lib・Canvas・正規表現の実装メモ
emoji: "🔒"
type: "tech"
topics: ["javascript", "pdf", "security", "browser", "webdev"]
published: true
---

「無料のオンラインツール」で請求書や顧客CSVや契約書PDFをアップロードしたことはないでしょうか。便利さの代わりに、見知らぬサーバーへデータを預けている状態です。

個人開発で「ファイルをサーバーに送らない」業務ツールを8つ公開しました。この記事では、機能の宣伝ではなく、実装上の判断と限界だけを短くまとめます。

無料ツール一覧：https://ellootools.com/ja/tools/?utm_source=zenn&utm_medium=article&utm_campaign=ja_tools_20261228

## 作ったもの

| ツール | 処理 | 主な実装 | 割り切り |
|---|---|---|---|
| 請求書・見積書 PDF | 項目・税率・ロゴ → A4/Letter | HTML + 印刷CSS | 顧客情報は保存しない |
| PII マスキング | SSN・カード・メール・IBAN の検出 | 正規表現 + Luhn | 出力はテキスト（PDFは別ツール） |
| CSV クリーナー | 結合・重複削除・列操作 | File API + BOM付き出力 | クラウド同期なし |
| メール署名 | プレビュー → リッチコピー | Clipboard API | テンプレート縛りなし |
| ポリシー草案 | GDPR/CCPA チェック → HTML/MD | テンプレート生成 | 法的助言ではない |
| PDF 操作 | 結合・分割・回転・削除 | pdf-lib | パスワード付きPDFは不可 |
| QR コード | URL・vCard・Wi-Fi | Canvas（ライブラリ同梱） | 有効期限なしの静的コード |
| SPF/DMARC/DKIM | レコード生成・構文チェック | 文字列パース | 到達テストはしない |

## 設計方針は3つだけ

1. ファイルを受け取るサーバーAPIを作らない（静的 HTML + JavaScript のみ）
2. 処理は `File.arrayBuffer()` などでメモリに読み、タブ内で完結させる
3. 「できないこと・やらないこと」を UI に明記する

## 実装メモ

### 1. PDF 操作は pdf-lib をブラウザで動かす

```js
const bytes = await file.arrayBuffer();
const pdf = await PDFDocument.load(bytes); // 以降の結合・分割・回転もタブ内で完結
```

結合・分割・回転・ページ削除はすべてクライアント側です。パスワード付き PDF は開けないため、UI で先に明示しています。

### 2. 「黒塗り」は矩形を重ねるだけでは不十分

黒い矩形をページに重ねるだけでは、元のテキストレイヤーが残ります。テキスト抽出すれば読めてしまうので、ページを canvas に描画して黒塗りを焼き込み、その画像でページを組み立て直します。

```js
const canvas = document.createElement("canvas");
// ページを canvas に描画し、黒い矩形を焼き込んでから
// その画像で新しい PDF ページを作り直す
```

これで「テキスト抽出で読めない」状態になります。ただし法的な適合証明ではないため、共有前に目視確認を促しています。

### 3. PII 検出は正規表現 + Luhn 検証

SSN・EIN・メール・電話番号・IBAN・口座番号は正規表現で候補を拾い、クレジットカードは Luhn で誤検出を減らします。

```js
function luhn(input) {
  let sum = 0;
  let alt = false;
  for (let i = input.length - 1; i >= 0; i--) {
    let n = Number(input[i]);
    if (alt) {
      n *= 2;
      if (n > 9) n -= 9;
    }
    sum += n;
    alt = !alt;
  }
  return sum % 10 === 0;
}
```

出力はあくまで「伏せ字にしたテキスト」です。PDF の文字レイヤーごと消したい場合は、画像化して焼き込む別ツール（RedactPDF）に分けています。

### 4. CSV は UTF-8 BOM 付きで出力する

Excel で開いたときに文字化けしないよう、BOM を付けて保存します。結合・重複削除・列の並べ替えもクライアント処理です。

```js
const blob = new Blob(["\uFEFF" + csv], { type: "text/csv;charset=utf-8" });
```

### 5. QR コードは端末内で生成

ライブラリを同梱し、Canvas 描画から PNG / SVG をその場でダウンロードします。期限付き QR やリダイレクト追跡はありません。

### 6. DNS（SPF/DMARC/DKIM）は構文とルックアップ数まで

SPF の lookup 数（include, a, mx, ptr, exists, redirect など）を数え、上限超過になりやすい構成に警告します。DMARC の必須項目や DKIM の構文もチェックします。実際の到達テストやメール送信は行いません。

## 本当に送信していないか確認する

- ツールを開き、F12 で **DevTools → Network** を開く
- **Preserve log** にチェックを入れる
- サンプルファイルで実際に処理を実行する
- **Fetch/XHR** で絞り込み、ファイルを運ぶリクエストが 0 件であることを確認する
- ページを開いた後に Wi-Fi を切っても動作する

## 有料の「次の一歩」は必要なときだけ

- **Receipt2CSV — $49 買い切り**（無料プレビューは1日3回）：レシート・カード明細の行を貼り付けて分類済みの経費 CSV に。 https://ellootools.com/receipt2csv/?utm_source=zenn&utm_medium=article&utm_campaign=ja_tools_20261228
- **RedactPDF — $29 買い切り Pro**（1日10ページ無料）：PDF を画像化して黒塗りを焼き込み、テキストレイヤーごと消す。 https://ellootools.com/tools/redact-pdf/?utm_source=zenn&utm_medium=article&utm_campaign=ja_tools_20261228
- **MailGuard DNS — $29 Agency Pack**：50ドメイン一括 CLI、クライアントレポート、DNS 展開 SOP。 https://ellootools.com/tools/mailguard-dns/?utm_source=zenn&utm_medium=article&utm_campaign=ja_tools_20261228
- **GEO/AEO ミニ診断 — $99**：公開サイトの5領域点検と優先修正5件。無料チェック： https://ellootools.com/geo-check/?utm_source=zenn&utm_medium=article&utm_campaign=ja_tools_20261228
- **All-Access パス — $249/年 または $499 買い切り**：36本のブラウザアプリ全体。 https://ellootools.com/ja/?utm_source=zenn&utm_medium=article&utm_campaign=ja_tools_20261228#pass

デジタル商品のため、ダウンロード後の返金はできません。確認できたファイル不具合は無償で修正・再送します。

## まとめ

「登録不要・アップロードなし」は、ファイルの中身を見られないための一番シンプルな仕組みです。実装も、サーバーを持たない分だけ素直になります。

まずは一覧ページから、いま困っている作業のツールを1つだけ開いてみてください。

https://ellootools.com/ja/tools/?utm_source=zenn&utm_medium=article&utm_campaign=ja_tools_20261228
