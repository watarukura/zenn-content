---
title: "aws-emulatorでterraform applyまでCIで確認する"
emoji: "👌"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [ "terraform", "AWS" ]
published: true
---

terraform validateしてterraform
planして、問題なく実行できるのにapplyでエラーになったことがある方も多いのではないでしょうか？  
AWSにsandboxアカウントを作ってterraform
applyまで確認したりtestを書いたりすれば安心だなーと常々思ってはいるのですが、なかなか難しいです。  
そこで、aws-emulatorでapplyまでCIで確認する方法を紹介します。

## 成果物

<https://github.com/watarukura/aws-emulator-study>

## セットアップ

Dockerfileは公式ドキュメントから持ってきてください。  
公式ドキュメント: [Getting started with Docker](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started-docker.html)

docker composeで起動できるようにcompose.yamlを用意します。

```yaml
---
services:
  aws-emulator:
    build:
      dockerfile: ./Dockerfile
    user: "${AWS_EMULATOR_UID:-1000}:${AWS_EMULATOR_GID:-1000}"
    environment:
      HOME: /home/emulator
      EMULATOR_TELEMETRY: "off"
    command: [ "-p", "9297" ]
    ports:
      - "127.0.0.1:9297:9297"
    volumes:
      - ./.aws/emulator:/home/emulator/.aws/emulator
    mem_limit: 2g
    memswap_limit: 2g
```

UID/GIDはGitHub Actions上での実行のために設定しているものです。

## 構築するAWSアーキテクチャ

AWS上にWeb APIを提供する、ありがちなアーキテクチャを作ってみます。  
Regional NAT Gatewayにしようかと思ったのですが、aws-emulatorが非対応だったため断念。  
IPv6 onlyもいずれ作ってみたいところですが、一旦はIPv4 onlyとしています。

```mermaid
---
title: emu環境
---
graph LR
%% stakeholders
    User
    Externals
%% cdn
    CloudFront
    WAF
    VPCOrigin
%% app
    ALB
    ECS[ECS Service]
%% database
    RDS[RDS Aurora\nPostgreSQL]
    ElastiCache[ElastiCache\nValkey]
%% network
    NATGW[NAT Gateway]
    VPCES3[S3 Gateway Endpoint]
%% VPC and Subnets as subgraph
    subgraph AWS[dev-emu]
        CloudFront
        WAF
        S3
        subgraph VPC[dev-emu-vpc]
            VPCOrigin
            VPCES3
            subgraph PublicSubnet[dev-public-1a/c]
                NATGW
            end
            subgraph PrivateSubnetApp[dev-private-app-1a/c]
                ALB
                ECS
            end
            subgraph PrivateSubnetDB[dev-private-db-1a/c]
                RDS
                ElastiCache
            end
        end
    end
%% Connections 
    User --> CloudFront --> VPCOrigin --> ALB --> ECS
    CloudFront --- WAF
    ECS --> NATGW ---> Externals
    ECS --> VPCES3 --> S3
    ECS --> RDS
```

## module分割

```shell
❯ tree -d        
.
├── docs
├── envs
│   └── dev
│       ├── cdn      # CloudFront + WAF
│       ├── compute  # ECS + ALB
│       ├── database # RDS + ElastiCache
│       └── network  # VPC
└── modules
    ├── cdn
    ├── compute
    ├── database
    └── network
```

aws-emulatorを使う環境をdev、実環境はstg / prdを配置する想定です。

```mermaid
graph TD
    network --> compute --> cdn
    compute --> database
    network --> database
```

network moduleはどこにも依存がありません。  
compute moduleはnetworkに依存するため、networkより後でapplyする必要があります。  
cdn moduleはcompute moduleに、database moduleはnetworkとcompute moduleに依存します。  
そのため、network -> compute -> cdn -> databaseの順にapplyするようにGitHub Actions workflowを作成します。

日頃のterraform運用でmodule間の依存関係を気にしなければならないケースは経験上少ないです。  
が、毎回AWS環境を一から全部構築するaws-emulatorでは、module間の依存関係が重要です。  
依存が一方向になるようにmoduleを分割、設計したいときに補助が欲しいところですが、現状はそのようなツールがないので人間が気をつける必要があります。  
module間でリソースを参照する際はterraform_remote_state を使用していますが、循環参照に注意しなければなりません。  
ここを補助してくれるツールが欲しいところです。

## terraform管理外のリソース

以下はterraformでresourceを作成せず、参照する場合はdata sourceを使用します。

- tfstate配置用のS3バケット
- Route53 hosted zone
- Secrets Manager および Parameter Store

そのため、direnvで環境変数を設定する際に、合わせて上記のリソースをaws cliで作成しています。  
また、ECSサービス・ECSタスク定義はecspressoを使ってdeployする想定で、terraform管理はしません。

## ローカルでの実行

```bash
# aws-emulator を起動する
AWS_EMULATOR_UID="$(id -u)" AWS_EMULATOR_GID="$(id -g)" docker compose up -d
# Emulator の証明書・認証情報は .aws/emulator に保存される
# 環境変数を読み込み、tfstate用のバケットを作成する
direnv allow
# terraform apply
cd envs/dev/network
terraform init
terraform apply
```

```shell
# ...前半略
Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

module.network.aws_eip.nat_1a: Creating...
module.network.aws_eip.nat_1c: Creating...
module.network.aws_vpc.this: Creating...
module.network.aws_s3_bucket.flow_log: Creating...
module.network.aws_s3_bucket.flow_log: Creation complete after 0s [id=dev-emu-vpc-flowlog]
module.network.aws_eip.nat_1a: Creation complete after 0s [id=eipalloc-000000000000000cb]
module.network.aws_eip.nat_1c: Creation complete after 0s [id=eipalloc-000000000000000ca]
module.network.aws_s3_bucket_public_access_block.flow_log: Creating...
module.network.aws_s3_bucket_server_side_encryption_configuration.flow_log: Creating...
module.network.aws_s3_bucket_policy.flow_log: Creating...
module.network.aws_s3_bucket_public_access_block.flow_log: Creation complete after 0s [id=dev-emu-vpc-flowlog]
module.network.aws_s3_bucket_policy.flow_log: Creation complete after 0s [id=dev-emu-vpc-flowlog]
module.network.aws_s3_bucket_server_side_encryption_configuration.flow_log: Creation complete after 0s [id=dev-emu-vpc-flowlog]
module.network.aws_s3_bucket_lifecycle_configuration.flow_log: Creating...
module.network.aws_vpc.this: Creation complete after 0s [id=vpc-000000000000000c1]
module.network.aws_internet_gateway.this: Creating...
module.network.aws_subnet.private_db_1a: Creating...
module.network.aws_route_table.private_1a: Creating...
module.network.aws_subnet.public_1a: Creating...
module.network.aws_route_table.private_1c: Creating...
module.network.aws_subnet.private_db_1c: Creating...
module.network.aws_subnet.public_1c: Creating...
module.network.aws_subnet.private_app_1a: Creating...
module.network.aws_flow_log.this: Creating...
module.network.aws_subnet.private_db_1c: Creation complete after 0s [id=subnet-000000000000000e6]
module.network.aws_subnet.public_1a: Creation complete after 0s [id=subnet-000000000000000e2]
module.network.aws_subnet.private_db_1a: Creation complete after 0s [id=subnet-000000000000000de]
module.network.aws_subnet.private_app_1a: Creation complete after 0s [id=subnet-000000000000000e0]
module.network.aws_subnet.public_1c: Creation complete after 0s [id=subnet-000000000000000e4]
module.network.aws_route_table.public: Creating...
module.network.aws_subnet.private_app_1c: Creating...
module.network.aws_internet_gateway.this: Creation complete after 0s [id=igw-000000000000000db]
module.network.aws_subnet.private_app_1c: Creation complete after 0s [id=subnet-000000000000000e8]
module.network.aws_nat_gateway.nat_1a: Creating...
module.network.aws_nat_gateway.nat_1c: Creating...
module.network.aws_flow_log.this: Creation complete after 0s [id=fl-000000000000000f1]
module.network.aws_route_table.private_1c: Creation complete after 0s [id=rtb-000000000000000dc]
module.network.aws_route_table.private_1a: Creation complete after 0s [id=rtb-000000000000000dd]
module.network.aws_route_table_association.private_db_1c: Creating...
module.network.aws_route_table_association.private_db_1a: Creating...
module.network.aws_route_table_association.private_app_1a: Creating...
module.network.aws_route_table_association.private_app_1c: Creating...
module.network.aws_route_table.public: Creation complete after 0s [id=rtb-000000000000000ea]
module.network.aws_route_table_association.public_1c: Creating...
module.network.aws_route_table_association.public_1a: Creating...
module.network.aws_route.public_igw: Creating...
module.network.aws_route_table_association.private_db_1c: Creation complete after 0s [id=rtbassoc-000000000000000f5]
module.network.aws_route_table_association.private_db_1a: Creation complete after 0s [id=rtbassoc-000000000000000f2]
module.network.aws_route_table_association.private_app_1c: Creation complete after 0s [id=rtbassoc-000000000000000f4]
module.network.aws_route_table_association.private_app_1a: Creation complete after 0s [id=rtbassoc-000000000000000f3]
module.network.aws_route_table_association.public_1c: Creation complete after 0s [id=rtbassoc-000000000000000f6]
module.network.aws_route_table_association.public_1a: Creation complete after 0s [id=rtbassoc-000000000000000f7]
module.network.aws_route.public_igw: Creation complete after 0s [id=r-rtb-000000000000000ea1080289494]
module.network.aws_nat_gateway.nat_1a: Creation complete after 1s [id=nat-000000000000000ef]
module.network.aws_nat_gateway.nat_1c: Creation complete after 1s [id=nat-000000000000000ec]
module.network.aws_route.private_1a_nat: Creating...
module.network.aws_route.private_1c_nat: Creating...
module.network.aws_route.private_1a_nat: Creation complete after 0s [id=r-rtb-000000000000000dd1080289494]
module.network.aws_route.private_1c_nat: Creation complete after 0s [id=r-rtb-000000000000000dc1080289494]
module.network.aws_s3_bucket_lifecycle_configuration.flow_log: Still creating... [00m10s elapsed]
module.network.aws_s3_bucket_lifecycle_configuration.flow_log: Still creating... [00m20s elapsed]
module.network.aws_s3_bucket_lifecycle_configuration.flow_log: Still creating... [00m30s elapsed]
module.network.aws_s3_bucket_lifecycle_configuration.flow_log: Still creating... [00m40s elapsed]
module.network.aws_s3_bucket_lifecycle_configuration.flow_log: Still creating... [00m50s elapsed]
module.network.aws_s3_bucket_lifecycle_configuration.flow_log: Creation complete after 55s [id=dev-emu-vpc-flowlog]

Apply complete! Resources: 30 added, 0 changed, 0 destroyed.

Outputs:

private_app_subnet_ids = [
  "subnet-000000000000000e0",
  "subnet-000000000000000e8",
]
vpc_cidr = "10.0.0.0/16"
vpc_id = "vpc-000000000000000c1"
```

あっという間に terraform apply が完了します。  
(aws_s3_bucket_lifecycle_configuration だけなぜか1分くらい掛かりますが...)

## CIで実行

![img.png](images/20261207_github_actions_log.png)

各moduleで1分程度掛かっています。  
実際にAWS上に構築した場合はcdn moduleにはもっと時間がかかるはず。

## まとめ

aws-emulator、なかなか面白いです。  
複数repoで使い回せるmoduleの開発をしたいときなんかには役に立ちそう。  
Publicなterraformのrepositoryでサンプルアーキテクチャを紹介する、みたいな使い方にも良いかも知れません。
