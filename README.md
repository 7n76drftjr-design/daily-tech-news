# Daily AI News

AIニュースを毎日自動収集し、閲覧しやすいHTMLとして生成するプロジェクトです。

## 方針
- 掲載カテゴリは「AIニュース」のみ
- OpenAI、Google Researchなどの公式RSSを定期取得
- GitHub Actionsで毎日8:00（日本時間）ごろにHTMLを更新
- 手動実行にも対応

## 実行
GitHubの **Actions** から `Update Daily AI News` を選び、`Run workflow` を実行してください。

## ローカル実行
```bash
python scripts/build_news.py
```
生成物は `index.html` です。
