# 明細ローカルCSV — 銀行・クレカ明細PDF（パスワード解除対応）＆明細CSV 完全オフライン変換

**銀行・クレジットカードの Web 明細 PDF や過去明細 CSV をクラウドへ一切アップロードせず解析し、1 円単位の残高自動検算付きで freee・マネーフォワード 27 列・弥生 25 列（純 Shift-JIS）へ変換。買い切り・月額 0 円。**

- 🚀 **[今すぐ試す：1クリック無料デモ（登録不要・サンプル明細で残高検算体験）](https://mscsupport2026-lab.github.io/meisai-csv-demo/)**
- 🆓 **[無料オフラインHTML版 Lite（¥0・BOOTH）](https://mg-ventures.booth.pm/items/9258021)**
- 💼 **[フル版 Pro（¥3,980 買い切り・無制限行数＋パスワード付きPDF対応＋会計3社出力）](https://mg-ventures.booth.pm/items/9258040)**

![明細ローカルCSV 実行プレビュー](assets/meisai-local-preview.png)

---

## 外部送信ゼロを「5秒で自分で検証」できます

単一 HTML（約 3.4 MB・Mozilla PDF.js＆日本語 CMap 9 種ローカル内蔵）へ厳格な `Content-Security-Policy: default-src 'none'; connect-src 'none';` を実装しています。**DevTools → Network**（または機内モード）で銀行・クレカ明細 PDF を処理しても **外部通信 0 件（0 bytes）** を誰でも検証できます。

---

## 主な特徴

- **パスワード保護された Web 明細 PDF のローカル解除に対応**（パスワードも本文も外部送信ゼロ）
- **1 円単位の残高自動検算**：昇順・降順を自動判別し、全行の残高推移に 1 円でもズレがあれば即アラート表示
- **和暦（令和 / R8 等）正規化＆2 行折り返し摘要の自動結合**：PDF 座標クラスタリングで崩れやすい日本語明細を構造化
- **会計 3 社 1 クリック出力**：freee・マネーフォワード 27 列・弥生会計 25 列（ヘッダーなし純 Shift-JIS）対応
- **1 ライセンスで複数 PC 永続利用・v1.x 無料アップデート・購入後 14 日以内の不具合無償修正対応**

---

## 正直な制限事項・免責

- **テキスト層付き Web 明細 PDF** および **明細 CSV** に対応。紙をスキャンした画像のみの PDF（OCR 必須）は非対応です。
- 本ツールは明細データ抽出・検算・変換補助ソフトウェアであり、税務相談や申告代行を行うものではありません。

---

## 関連する無料シミュレーター・技術解説（全14ツール）

- 💴 **[会計ソフト3社「2年目以降＆3年累計」コスト比較シミュレーター（2026年12月MF改定反映）](https://mscsupport2026-lab.github.io/accounting-cost-watch/)**
- 🧮 **[クリエイター8販路 手取り計算＆会計3社CSV 定点ウォッチDB（無料）](https://mscsupport2026-lab.github.io/fee-watch/)**
- 📘 **[技術解説：銀行明細PDFの座標クラスタリング＆弥生25列出力（Zenn）](https://zenn.dev/mg_ventures/articles/9dd55636c9421f)**
- 📝 **[実務ガイド：銀行・クレカ明細PDFの残高1円ズレ自動検算（note）](https://note.com/hiroshima1989/n/n4ed5cade0a4d)**
- 🛠️ **[MG Ventures 無料ローカルツール館（全14ツール一覧）](https://mscsupport2026-lab.github.io/)**
