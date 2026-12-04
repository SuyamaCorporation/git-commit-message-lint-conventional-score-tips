# Gitコミットメッセージ lint

## 概要
コミットメッセージを入力するとConventional Commits規約への準拠スコアを0〜100で評価。type/scope/subject/body/footerを解析し、各項目の合否と改善ヒントを表示。良い例・悪い例のプリセットボタン付き、LocalStorageに最近10件の履歴を保存。

## 使い方
1. テキストエリアにコミットメッセージを入力すると即座にスコアと解析結果が表示される
2. プリセットボタン（良い例3種・悪い例3種）でサンプルを読み込んで評価の仕組みを理解できる
3. 履歴パネルで過去のスコアを確認し、クリックして再評価できる

## 技術スタック
純静的SPA / Tailwind CSS CDN / 自前Conventional Commitsパーサー / LocalStorage（最近10件履歴）
