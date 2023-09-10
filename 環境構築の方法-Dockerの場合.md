Dockerを使った環境構築には、もちろんのことDockerのインストールが必要になります。
以下のサイトにインストール手順があるので、参考にしながらインストールお願いします。(個人のサイトとかのほうがわかりやすいのかもしれないです)

[Docker docs - Get Docker](https://docs.docker.com/get-docker/)

1. docker-compose upを実行して、開発環境をビルドして、起動する

```terminal
docker-compose up
```

2. /web に .env.development.localを追加

`SECRET_COOKIE_PASSWORD`にクッキーのパスワードを書いてください

```code
SECRET_COOKIE_PASSWORD=
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_API_ENDPOINT="http://localhost:8000"
API_ENDPOINT="http://api:8000"
```

3. /api に .env を追加

Google認証するための`client_id`と`client_secret`を入れてください

```code
API_GOOGLE_CLIENT_ID=
API_GOOGLE_CLIENT_SECRET=
API_RELOAD=true
```

4. Next.jsが起動できたかを確認

`http://localhost:3000/` にアクセスして、コンパイルを終わるまで待つと無事に画面が表示されると思います。
