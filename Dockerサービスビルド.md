# 目的

プロジェクトのソースファイルを削除せずに、DockerComposeサービスを再ビルドします。

# DockerComposeサービスの個別ビルド

`/script/build.services`以下のshファイルを実行します。  
ファイル名をサービス名として処理内で使用するため、ファイル名は変更しないでください。

```sh
# 実行例
cd script/build.services
./laravel.app.backend.sh
```