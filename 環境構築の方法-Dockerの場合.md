# Docker - 環境構築

Dockerを使った環境構築には、もちろんのことDockerのインストールが必要になります。
以下のサイトにインストール手順があるので、参考にしながらインストールお願いします。(個人のサイトとかのほうがわかりやすいのかもしれないです)

[Docker docs - Get Docker](https://docs.docker.com/get-docker/)

1. docker-compose upを実行して、開発環境をビルドして、起動する
```terminal
docker-compose up
```

2. Next.jsが起動できたかを確認

`http://localhost:3000/` にアクセスして、コンパイルを終わるまで待つと無事に画面が表示されると思います。
