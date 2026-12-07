# creditcard-ninja

「審査の不安、ほんとのところ」（クレジットカード比較サイト）の Ninja ホームページデプロイ用リポジトリ。

- サイト名：審査の不安、ほんとのところ（仮名）
- URL：https://cardshinsa.nomaki.jp/（2026-12-06 単独公開の決定により、このドメインで確定として扱う）
- 構成：`site/` 以下が公開ファイル一式（トップ＋属性別4ページ＋審査の仕組み＋比較＋キャンペーンの読み方＋落ちた後の立て直し＋FAQ＋検索＋運営者情報＋プライバシー＝12ページ、sitemap.xml、robots.txt）
- デプロイ：`main` への push で GitHub Actions（`.github/workflows/deploy.yml`）が `site/` を curl FTPS で Ninja サーバーへアップロードする
- 必要な Secrets：`FTP_SERVER` / `FTP_USERNAME` / `FTP_PASSWORD`（スペース取得後に登録する。未登録の間はデプロイを実行しない）
- 正本と分割スクリプト：`~/workspace/creditcard-site/`（split/）

<!-- deploy retrigger 2026-12-08 -->
