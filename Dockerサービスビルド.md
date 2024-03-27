# 目的

プロジェクトのソースファイルを削除せずに、Dockerサービスを再ビルドします。

# コンテナ個別ビルド

`/script/build.services`以下のshファイルを実行します。
ファイル名がDockerDomposeサービス名として使用されますので、ファイル名は変更しないでください。

```sh
# 実行例
cd script/build.services
./laravel.app.backend.sh
```