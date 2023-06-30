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
| API Gateway | SPA資材、ellaデータストアへのアクセスAPI、デレステDBへのRP |
| Cognito | ella利用ユーザ管理、認証認可 |

### AWSアカウントについて
- ellaで利用するAWSアカウントについては毎年作成し、原則として無料利用枠のなかで各サービスを利用する。
- メールアドレスはG Suiteのグループとして作成し、管理者(ppoi)のみをメンバーとする。
  1. ~~ella-aws-01~~
  2. ella-aws-02 (2023/06/20～)

### Cognito
- ella利用者用のCognitoユーザプールを作成する
- API Gatewayのオーソライザとしてella利用者用Cognitoユーザプールを設定し、認可を行う
