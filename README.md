# azn-llmo-dashboard

IDEA LLMO ダッシュボード（Monitoring / Strategy / 変化レポート）の公開用リポジトリ。

## 公開URL（`idea-llmo.github.io` 配下。旧 `hibiki-nabetani-ideatech.github.io` は更新停止）

| | URL |
|---|---|
| ランディング（入口） | https://idea-llmo.github.io/azn-llmo-dashboard/v2/ |
| Monitoring | https://idea-llmo.github.io/azn-llmo-dashboard/monitoring/v2/ |
| Strategy | https://idea-llmo.github.io/azn-llmo-dashboard/strategy/v2/ |
| LLMO 変化レポート | https://idea-llmo.github.io/azn-llmo-dashboard/v2/report/ |

> 旧URL（`https://hibiki-nabetani-ideatech.github.io/azn-llmo-dashboard/`）は本リポジトリへ移行済みで、**今後は更新しません**。

## アクセス

全ページ **パスワード保護** されています。
ページ本体を **AES-256-GCM**（鍵導出は PBKDF2-HMAC-SHA256 / 310,000回）で暗号化しており、
正しいパスワードを入力するまでソースからも内容は読み取れません。
復号はブラウザの WebCrypto で行うため外部ライブラリは不要です。

パスワードは別途お伝えします。同一ブラウザでは初回入力のみで、以降は再入力なしで
各ページを行き来できます（「このブラウザに記憶する」をオフにした場合はタブを閉じるまで保持）。

検索エンジンからは `robots.txt` と各ページの `noindex` で除外しています。

## このリポジトリに含めていないもの

本リポジトリは **公開ページ（暗号化済みHTML）のみ** を置いています。
以下はリポジトリに含めていません（暗号化の意味がなくなるため）。

- 暗号化前の平文HTML
- 生成パイプライン（Brand Radar のパース、診断結果、ペルソナ分析、一次情報リサーチ）

これらは別途チャットで平文ファイル（HTML / PDF / docx）としてお渡ししています。
月次更新時は、生成した平文HTMLを AES-256-GCM で暗号化したうえで、下記4ファイルを上書きコミットします。

## 構成（現行は v2 系統）

```
v2/index.html            ランディング（Monitoring / Strategy / Report への入口）
v2/report/index.html     LLMO 変化レポート（月次・全XXページ）
monitoring/v2/index.html Dashboard / Monitoring
strategy/v2/index.html   Dashboard / Strategy
index.html               旧ルートLP（v2 入口への案内）
robots.txt               検索エンジン除外
```

すべて外部依存なしの単一HTMLです（Chart.js もインライン埋め込み済み）。
