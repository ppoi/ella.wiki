# ellaシステム構成

- 基本的にはAWSのサーバレスサービス群で構成する。
- サービスのドメインは`ella.tsukuba-bunko.org`とする。

## 利用するAWSサービス

### 概要

| サービス名 | 利用内容 |
|:---------:|:---------:|
| Certificate Manager | `ella.tsukuba-bunko.org`のサーバ証明書管理 |
| CloudFront | S3上のSPA資材およびAPI Gatewayへのインタフェース |
| S3 | SPA資材、ellaデータストア(データファイルおよびコンテンツデータの格納) |
| API Gateway | ellaデータストアへのアクセスAPI、デレステDBへのRP |
| Cognito | ella利用ユーザ管理、認証認可 |

### AWSアカウントについて
- ellaで利用するAWSアカウントについては毎年作成し、原則として無料利用枠のなかで各サービスを利用する。
- メールアドレスはG Suiteのグループとして作成し、管理者(ppoi)のみをメンバーとする。
  1. ~~ella-aws-01~~
  2. ella-aws-02 (2023/06/20～)

### Cognito
- ella利用者用のCognitoユーザプールを作成しIdPとして利用
- SPAはOIDCにしたがってCognito認証エンドポイント、トークンエンドポイントを利用する。
  - 認証エンドポイントはCognito Hosted UIを利用
  - コールバックとしてSPAルートパスを指定。コールバックで通知される認証コードからCognitoトークンエンドポイントを通して認可トークンに変換し、localStorageで管理する。

### API Gateway
- REST API(エッジ最適化)を利用し、以下の2系統のリソースを用意する
  - データストアAPI
    - S3のデータ保存用バケットへのプロキシとして作成
  - デレステDBプロキシAPI
    - デレステDBに対するCORSを実現するためのリバースプロキシ
- ルートを除く全てのリソースはCognitoオーソライザによって保護される
  - 使用するユーザプールは前述のellaユーザプールを指定
  - カスタムスコープは使用しない(`access_token`ではなく`id_token`で認可する)
