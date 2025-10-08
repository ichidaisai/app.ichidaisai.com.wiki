# 開発ドキュメント

このドキュメントでは
- リンク集
- 技術スタック
- 開発フロー
- Pull Requestの出し方
- commit messageの書き方
- リリースフロー

について説明します。

また、
[環境構築](https://github.com/app.ichidaisai.com/wiki/%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)
は別ページで説明しています。

## リンク集
- [本番環境](https://2025.ichidaisai.com/)
- [Figma](figma.com/design/hRPJaWzbl7ViEkH10AEbzy/2025広島市立大学-大学祭)
- [ドキュメント](https://github.com/app.ichidaisai.com/wiki)

## 技術スタック
- フロントエンド
  - フレームワーク: Next.js + TypeScript
- データベース
  - Firestore
- インフラ
  - Cloudflare
  - さくらのクラウド

## 開発ツール
- パッケージ管理: pnpm
- CI/CD: GitHub Actions

## 開発フロー
ブランチの運用
git flowを採用してます

- mainブランチ
  - 本番環境にデプロイされているもの
  - 常にデプロイできる状態を保つため、レビューの通っていないcommitはpushしないこと

- developブランチ
  - 開発環境で使用されているもの
  - 新機能の実装や修正など、開発中の変更をまとめるブランチです

- featureブランチ, fixブランチ
  - developブランチから作成して、developブランチにmergeする

## Pull Requestの出し方
- PRを作成する際は、developブランチに向けてPRを出してください
  - フロントエンドの変更の際は関連する画面のスクショも載せてください

- PRを作成したらDiscordで @t_taku0427 か @hina_928 にメンションをつけてレビュー依頼を投げてください
  - 1人以上からapproveをもらい、PRをマージしたらタスク完了です


## commit messageの書き方
[Conventional Commits](https://www.conventionalcommits.org/ja/v1.0.0/)を推奨しています。

↓がとても参考になるのでこちらに則るかたちでお願いします。<br/>
https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages/

## リリースフロー
- リリースタイミング
  - リリースしたくなったタイミングでします。
