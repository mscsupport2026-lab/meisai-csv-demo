# 明細ローカルCSV — 銀行・クレカWeb明細PDF/CSV 完全オフライン変換＆残高自動照合デモ

> **無料Liteと Pro の違い（先にお読みください）**
> このページは「明細ローカルCSV」の無料Liteデモです。全処理はブラウザ内（CSP connect-src 'none'）で完結し、明細データを外部送信しません。

## 無料Lite（¥0）vs Pro（¥3,980）— 比較表
| 項目 | 無料Lite（このデモ） | Pro（買い切り ¥3,980） |
|---|---|---|
| 価格 | ¥0 | ¥3,980（買い切り・月額なし） |
| 処理場所 | ブラウザ内・通信ゼロ | 同左（単一HTMLファイル） |
| 明細の抽出・変換 | 基本変換を試用可 | 銀行・クレカ明細PDF／CSVの抽出、残高自動照合（1円単位） |
| 出力形式 | freee／MF／弥生 | freee／MF／弥生 |
| 入手先 | このデモページ | [BOOTH Pro版](https://mg-ventures.booth.pm/items/9258040)（[無料Lite版](https://mg-ventures.booth.pm/items/9258021)） |

![明細ローカルCSV Pro 実画面](assets/screenshot_meisai_csv_jp.png)

銀行やクレジットカードのWeb明細PDF（テキスト層付き）・CSVを、**クラウドへ一切アップロードせずに**ブラウザ内だけで解析・残高1円単位自動照合・CSV変換できるツール『明細ローカルCSV』の無料1クリック体験版です。

- **今すぐブラウザで試す（登録不要・無料デモ）**：[https://mscsupport2026-lab.github.io/meisai-csv-demo/](https://mscsupport2026-lab.github.io/meisai-csv-demo/)
- **有料フル版 Pro（¥3,980 買い切り・freee / MF27列 / 弥生25列 Shift-JIS）**：[https://mg-ventures.booth.pm/items/9258040](https://mg-ventures.booth.pm/items/9258040)
- **無料オフラインHTML版 Lite（¥0・BOOTH）**：[https://mg-ventures.booth.pm/items/9258021](https://mg-ventures.booth.pm/items/9258021)
- **解説記事（note）**：[https://note.com/hiroshima1989/n/n4ed5cade0a4d](https://note.com/hiroshima1989/n/n4ed5cade0a4d)

---

## 主な特徴

- **外部送信ゼロを技術的に強制**：`Content-Security-Policy: connect-src 'none'`＋Mozilla PDF.js（Apache 2.0）＆日本語CMap 9種をローカル内蔵。口座明細やパスワードが外部サーバーへ飛ぶことは物理的にありません。
- **残高1円ズレ自動検知**：銀行明細の昇順（古→新）・降順（新→古）を自動判別し、全行の残高検算を実施。
- **2行折り返し摘要の自動結合 & 和暦正規化**：令和/平成/`R8.01.15`/2桁西暦を `YYYY/MM/DD` へ自動統一。
- **無料デモ（先頭20件）vs フル版 Pro（¥3,980 買い切り）**：
  - 無料デモ：お手元のWeb明細PDF/CSVの抽出テスト・残高自動照合・先頭20件の5列CSV出力
  - フル版 Pro：件数無制限 ＋ **freee / マネーフォワード公式27列 / 弥生会計公式25列（純Shift-JIS）** ワンクリック出力

> **ご注意**：金融機関のWeb明細からダウンロードしたテキスト層付きPDF・CSV専用です（紙をスキャンした画像PDFは非対応）。購入前に必ず無料デモでお手元の明細が読めるかご確認ください。
> **免責**：本ツールは明細データの抽出・検算・CSV変換ツールであり、個別の税務相談・勘定科目判断は行いません。

---

## MG Ventures の他の無料オフラインデモ

- **クリ帳CSV ローカル**（BOOTH / ココナラ / FANBOX / Gumroad → 会計3社CSV）：[https://mscsupport2026-lab.github.io/kuricho-csv-demo/](https://mscsupport2026-lab.github.io/kuricho-csv-demo/)
- **差分ローカル**（契約書 Word `.docx` ↔ PDF 完全オフライン比較）：[https://mscsupport2026-lab.github.io/sabun-local-demo/](https://mscsupport2026-lab.github.io/sabun-local-demo/)


- 💴 **Free 3-Year Accounting Cost Watch (JP / Dec 2026 Verified):** https://mscsupport2026-lab.github.io/accounting-cost-watch/
