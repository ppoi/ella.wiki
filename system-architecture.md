# システム構成

- 基本的にはAWSのサーバレスサービス群で構成する。
- サービスのドメインは`ella.tsukuba-bunko.org`とする。

## 利用するAWSサービス
- 証明書管理
- CloudFront
- CloudFront Functions
- S3
  - SPAモジュール群の配布元
  - ellaデータストア
    - ellaデータファイル
    - 画像などのリソース
- API Gateway
  - ellaデータストアへのアクセスプロキシ
  - デレステDBへのアクセスプロキシ
- Cognito
  - ユーザ管理
  - 認証/認可
