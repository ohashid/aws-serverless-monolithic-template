# aws-serverless-monolithic-template

1 つの Lambda Web Function と 1 つの Aurora DSQL で動く、モノリシックなアプリケーション (Next.js など) 用の CloudFormation テンプレート。

| ファイル | 内容 |
|---|---|
| `0-s3-codebucket.yml` | Lambda Web Function のコード (.zip) 置き場 |
| `1-dsql.yml` | Aurora DSQL クラスタと、接続ポリシー・ロール |
| `2-lambda-webfuction.yml` | アプリの Web Function + CloudFront + OAC |

作成は番号順、削除は番号の逆順 (2 → 0) で行う。

## 構成

```
ブラウザ → CloudFront (HTTPS, 独自ドメイン) → OAC (SigV4 署名) → Web Function エンドポイント (IamAuth)
                 │                                                      └─ アプリ (Next.js) → Aurora DSQL (IAM 認証)
                 └─ アクセスログ → ログ用 S3 バケット (既定 1500 日で削除)
```

- Web Function のエンドポイントは `IamAuth` で、SigV4 署名のないリクエストは 403 になる。CloudFront (OAC) が署名して転送するので、利用者は CloudFront 経由でアクセスする。
  - ただし、エンドポイントのドメインはインターネットから到達でき、**ポリシーで許可された IAM ユーザーやロールの署名付きリクエストは、CloudFront を経由せずに受け付ける**。強い権限 (`lambda:*` など) を持つ人は直接呼び出せ、CloudFront の WAF も通らない点に注意する。
- CloudFront のビヘイビアは 2 つ。
  - `/_next/static/*`: CachingOptimized。ハッシュ付きの静的ファイルをキャッシュする。
  - それ以外: CachingDisabled。SSR、API ルート、Server Actions を、キャッシュせずにアプリへ渡す。
- 認証とセッションは、アプリが実装する (Cognito は使わない)。セッションは DB に保存する (後述)。
- 静的ファイル (`/_next/static/*`) も Web Function から配信する。トラフィックが多い場合は、S3 + CloudFront に分けることも検討する。

## リージョン

- 3 つのスタックを、**同じリージョン**に作成する。以下の例は `ap-northeast-1` (東京) を使う。別のリージョンを使う場合は、`--region` などの値を置き換える。
  - `Export` と `Fn::ImportValue` は、リージョン内でのみ参照できる (1 → 2)。
  - コードバケット (0) は、Web Function (2) と同じリージョンに作る必要がある。
  - Web Function と Aurora DSQL が利用できるリージョンを、事前に確認する。
- CloudFront はグローバルサービスで、リージョンに依存するのは S3 バケットだけ。
- **ACM 証明書だけは、スタックのリージョンに関わらず `us-east-1` で発行する** (CloudFront の仕様)。以下の例で `us-east-1` と書いてあるのは、この証明書だけ。

---

## 1. デプロイ手順

### 1-1. コードバケット (0)

```bash
aws cloudformation deploy \
  --region ap-northeast-1 \
  --template-file 0-s3-codebucket.yml \
  --stack-name app1-codebucket
```

バケット名は、既定で `bucket-code-<AccountId>-<Region>`。Output `BucketName` を控える。

**コードバケットは、アカウントとリージョンごとに 1 つあればよい。** 複数のプロジェクト (モノリス版、マルチレイヤー版など) で共用できる。
既定名 (`bucket-code-<AccountId>-<Region>`) のバケットがすでにあると、このスタックの作成は `already exists` で失敗する。これは作成済みという意味なので、次のようにする。

1. 失敗したスタック (`ROLLBACK_COMPLETE`) を削除する (`aws cloudformation delete-stack --stack-name <スタック名>`)。既存のバケットは消えない。
2. 既存のバケット名を、以降の手順の `CodeBucket` に指定して進む。
3. 既存のバケットのポリシーで、このプロジェクトの Web Function 名が許可されているか確認する (`0-s3-codebucket.yml` のパラメータ `FunctionNamePattern`。既定は `*` = すべて許可)。

共用している間は、コードバケットのスタックを削除しない (他のプロジェクトの Revision が、バケット内のコードを参照している)。

### 1-2. DSQL (1)

```bash
aws cloudformation deploy \
  --region ap-northeast-1 \
  --template-file 1-dsql.yml \
  --stack-name app1-dsql \
  --capabilities CAPABILITY_NAMED_IAM
# 管理用ロールのセッション時間などを変える場合は、末尾に次を追加する
#  --parameter-overrides DSQLConnectAdminRoleMaxSessionDuration=7200
```

| パラメータ | 既定値 | 説明 |
|---|---|---|
| `DSQLConnectAdminRoleMaxSessionDuration` | `3600` | `DSQLConnectAdminRole` (admin で接続) の最大セッション時間 (秒)。範囲は 3600〜43200 (1〜12 時間)。 |
| `DSQLConnectRoleMaxSessionDuration` | `3600` | `DSQLConnectRole` (一般ユーザーで接続。動作確認用) の最大セッション時間 (秒)。範囲は 3600〜43200。 |
| `DSQLSwitchRoleAccount` | (空) | 上の 2 つのロールを AssumeRole できるアカウント ID。空ならこのアカウント。**アカウント内で `sts:AssumeRole` を許可された全員が使える**ので、本番では信頼先を絞る。 |
| `DSQLDeletionProtection` | `false` | クラスタの削除保護。`true` の間は、クラスタとスタックを削除できない (データの誤削除を防ぐ)。本番では `true` を推奨。 |

- IAM Identity Center (SSO) でログインした人や、別のロールから AssumeRole する場合 (ロールの連鎖) は、セッション時間の設定に関わらず **最大 1 時間** になる。最大値が効くのは、IAM ユーザーの認証情報から直接 AssumeRole する場合だけ。
- 1 時間を超えて使う場合は、先に `DSQLConnectAdminRoleMaxSessionDuration` を必要な秒数以上にしてスタックを更新し、AssumeRole のときに `--duration-seconds` で指定する (パラメータの値以下)。既定値 3600 のままでは、次の例 (7200 秒) はエラーになる。
  ```bash
  aws sts assume-role --role-arn <DSQLConnectAdminRoleOutput> \
    --role-session-name "$(whoami)-dsql-admin" --duration-seconds 7200
  ```
- DB 接続用の認証トークン (`generate-db-connect-admin-auth-token`) は、ロールのセッションとは別に有効期限を持つ。接続し直すときは、トークンを作り直す。

> **注意 (検証用の設定)**: 2 つのロールの信頼ポリシーは、`Principal` をアカウント全体 (`DSQLSwitchRoleAccount`、空ならこのアカウント) にしている。
> そのため、アカウント内で `sts:AssumeRole` を許可された人 (`AdministratorAccess` などを持つ人を含む) は、誰でも `DSQLConnectAdminRole` を使って **admin で DB に接続できる**。
> このテンプレートは検証用として、この設定のまま使う。次の点に注意して扱う。
>
> - 本番データや個人情報を、このクラスタに入れない。
> - 利用者が限られた検証用アカウントで使う。多くの人がアクセスできるアカウントには作らない。
> - `DSQLSwitchRoleAccount` に別のアカウント ID を指定すると、そのアカウントの人も使えるようになる。指定する場合は、相手のアカウントを確認する。
> - 本番で使う場合は、信頼ポリシーで使える人を絞る (`aws:PrincipalArn` の条件で特定のロールやユーザーに限る、MFA を必須にするなど)。

作成後、Output を確認する。

| Output | 内容 |
|---|---|
| `DSQLClusterEndpointOutput` | クラスタのエンドポイント (`<id>.dsql.<region>.on.aws`) |
| `DSQLConnectAdminRoleOutput` | `admin` で接続するために AssumeRole するロール (マイグレーションなどの管理作業用) |

### 1-3. アプリのビルドと配置

Next.js の `next.config.js` に `output: "standalone"` を設定してビルドし、ZIP を作る。ZIP のルートに `index.js` を置く。

```bash
npm ci && npm run build

rm -rf bundle && mkdir bundle
cp -r .next/standalone/. bundle/
mkdir -p bundle/.next && cp -r .next/static bundle/.next/static
[ -d public ] && cp -r public bundle/public
cp deploy/index.js bundle/index.js      # 4-1 の起動ラッパー
(cd bundle && zip -qr ../app1.zip .)

aws s3api put-object --region ap-northeast-1 \
  --bucket <0 の Output BucketName> --key app/app1.zip --body app1.zip
```

`put-object` の出力にある `VersionId` を控える。

### 1-4. アプリ (2)

**初回 (スタックの作成) だけ**、`SessionSecret` に新しい鍵を生成して渡す。2 回目以降の手順は 1-7 を参照。

```bash
# 初回のみ。2 回目以降は、このコマンドをそのまま再実行しない (1-7 参照)
aws cloudformation deploy \
  --region ap-northeast-1 \
  --template-file 2-lambda-webfuction.yml \
  --stack-name app1-app \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    AppName=app1 \
    CodeBucket=<0 の Output BucketName> \
    CodeKey=app/app1.zip \
    CodeObjectVersion=<VersionId> \
    DSQLStackName=app1-dsql \
    SessionSecret=$(openssl rand -hex 32) \
    AcmCertificateArn=arn:aws:acm:us-east-1:<AccountId>:certificate/<id> \
    DistributionCNAME=app1.example.com \
    AppOrigin=https://app1.example.com
```

- 独自ドメインを使わない場合は、2 段階で作成する (1-8)。
- `SessionSecret=$(openssl rand -hex 32)` は、実行するたびに **別の鍵** を生成する。更新時に再実行すると鍵が変わり、ログイン中の全ユーザーのセッションが無効になる。
- 鍵を控えておく必要はない。2 回目以降は `SessionSecret` を指定しなければ、スタックに保存されている前回の値がそのまま使われる (1-7)。
- ZIP を置く前にこのスタックを作ると、Revision の作成が失敗する。
- Web Function のログは、このスタックが作るロググループ `/aws/lambda/web/WebFunction-<AppName>` と、その `.local` に出力される。保持期間はパラメータ `LogRetentionInDays` (既定 `30` 日) で変えられる。スタックを削除すると、ログも削除される。
  - **このテンプレートの変更前に作ったスタック** を更新する場合、Lambda が自動で作った同じ名前のロググループがあるため、作成が `already exists` で失敗する。先に `aws logs delete-log-group --log-group-name /aws/lambda/web/WebFunction-<AppName>` (と `.local` を付けた名前) で削除してから更新する (それまでのログは消える)。

### 1-5. DB ユーザーの作成 (初回のみ)

Web Function の実行ロールは `dsql:DbConnect` だけを持つ。アプリ用の DB ロールを作り、実行ロールに紐付ける。
`admin` で接続するには、`1-dsql.yml` の `DSQLConnectAdminRole` の資格情報が必要。

```bash
# DSQLConnectAdminRole を AssumeRole した資格情報 (または、そのロールを使うプロファイル) で実行する
ENDPOINT=<1 の Output DSQLClusterEndpointOutput>
export PGPASSWORD=$(aws dsql generate-db-connect-admin-auth-token --hostname "$ENDPOINT" --region ap-northeast-1)
psql "host=$ENDPOINT port=5432 dbname=postgres user=admin sslmode=require"
```

```sql
CREATE ROLE app_user WITH LOGIN;
AWS IAM GRANT app_user TO 'arn:aws:iam::<AccountId>:role/WebFunctionRole-app1';  -- 2 の Output WebFunctionRoleOutput
-- テーブルを作成したあと、アプリ用ロールに必要な権限を付与する (スキーマ名は、実際のものに置き換える)
-- GRANT USAGE ON SCHEMA public TO app_user;
-- GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_user;
```

- `app_user` は、パラメータ `DSQLClusterUser` の値と一致させる。
- マイグレーション (テーブルの作成) は、`admin` で実行する。アプリ用ロールにスキーマ変更の権限を与えない。
- DSQL の SQL の対応範囲や権限モデルは、公式ドキュメントで最新の内容を確認する。

### 1-6. DNS

独自ドメインを使う場合は、`DistributionCNAME` の名前に、Output `CloudFrontDistributionOutput` (`xxxx.cloudfront.net`) を指す Route 53 の ALIAS (A / AAAA) レコードか CNAME を作成する。このテンプレートでは、DNS レコードは作成しない。

### 1-7. 更新 (2 回目以降のデプロイ)

1. 新しい ZIP を、`put-object` で S3 に上げる。新しい `VersionId` が得られる。
2. 2 のスタックを、**変えるパラメータだけ** を指定して更新する。

```bash
# 2 回目以降。SessionSecret は指定しない (前回の値が使われる)
aws cloudformation deploy \
  --region ap-northeast-1 \
  --template-file 2-lambda-webfuction.yml \
  --stack-name app1-app \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    CodeObjectVersion=<新しい VersionId>
```

- `aws cloudformation deploy` は、既存のスタックを更新するとき、`--parameter-overrides` に書かなかったパラメータに **前回の値** を使う (テンプレートの既定値には戻らない)。そのため、`SessionSecret` を含め、変えないパラメータは書かなくてよい。
- `SessionSecret=...` を書くと、その値で上書きされる。初回のコマンド (1-4) をコピーして使う場合は、必ず `SessionSecret` の行を消す。
- コンソールから更新する場合は、`SessionSecret` で「既存の値を使用」を選ぶ。
- 鍵を意図的に変える (ローテーションする) ときだけ、`SessionSecret=$(openssl rand -hex 32)` を付けて更新する。全ユーザーが再ログインになるので、利用者に周知してから行う。

Revision は不変なので、`CodeObjectVersion` を変えないと新しいコードは反映されない。Revision が置き換わると、エンドポイントは新しい Revision に切り替わる。

### 1-8. 独自ドメインを使わない場合

CloudFront のドメイン (`xxxx.cloudfront.net`) はスタックの作成後に決まる。一方、`AppOrigin` (環境変数 `APP_ORIGIN`) は Web Function の設定なので、同じスタックの中で CloudFront のドメインを渡せない。そのため、2 段階で作成する。

1. 1-4 を、`AcmCertificateArn=`、`DistributionCNAME=`、`AppOrigin=` を空にして実行する。
2. Output `SiteUrl` (`https://xxxx.cloudfront.net`) を確認する。
   ```bash
   aws cloudformation describe-stacks --stack-name app1-app \
     --query "Stacks[0].Outputs[?OutputKey=='SiteUrl'].OutputValue" --output text
   ```
3. `AppOrigin` に、その URL を指定して更新する (`SessionSecret` は指定しない。1-7 と同じ)。
   ```bash
   aws cloudformation deploy \
     --region ap-northeast-1 \
     --template-file 2-lambda-webfuction.yml \
     --stack-name app1-app \
     --capabilities CAPABILITY_NAMED_IAM \
     --parameter-overrides \
       AppOrigin=https://xxxx.cloudfront.net
   ```
4. Next.js の `serverActions.allowedOrigins` (4-2) にも、`xxxx.cloudfront.net` を指定する。

`APP_ORIGIN` が未設定の間は、絶対 URL を作る処理 (リダイレクトなど) が正しく動かない。手順 3 が終わるまで、利用者に公開しない。

---

## 2. スタック間の受け渡し

| 値 | 提供元 | 受け取り方 |
|---|---|---|
| DSQL のクラスタエンドポイント / 接続ポリシー ARN | `1-dsql.yml` が Export (`<StackName>-ClusterEndpoint`, `<StackName>-ConnectPolicyArn`) | 2 が `Fn::ImportValue` で取得。パラメータ `DSQLStackName` に、1 のスタック名を指定する。 |
| コードバケット名 | 0 の Output `BucketName` | 2 のパラメータ `CodeBucket`。 |

Export が参照されている間は、1 のスタックを削除・変更できない (クラスタの置換も不可)。削除は番号の逆順で行う。

## 3. パラメータ (2-lambda-webfuction.yml)

| パラメータ | 既定値 | 説明 |
|---|---|---|
| `AppName` | `app1` | 関数、IAM ロール、ログバケット、OAC などの名前に使う。小文字・数字・ハイフンで 3〜20 文字 (バケット名にアカウント ID とリージョン名も含めるため)。 |
| `CodeBucket` | `bucket-code-xxxxxxxxxxxx-ap-northeast-1` | 0 の Output `BucketName`。**必ず上書きする。** |
| `CodeKey` / `CodeObjectVersion` | `app/app1.zip` / (空) | ZIP の S3 キーとバージョン ID。 |
| `MaxConcurrencyPerEnvironment` | `64` | 1 実行環境で並行して処理するリクエスト数 (1〜128)。DB の接続数を絞りたいときは下げる。 |
| `TimeoutSeconds` | `300` | リクエストあたりの最大時間 (3〜900 秒)。 |
| `LogRetentionInDays` | `30` | Web Function のロググループの保持期間 (日)。1、3、5、7、14、30、60、90 … 3653 (CloudWatch Logs が受け付ける値)。 |
| `LogBucketExpirationInDays` | `1500` | ログバケット (CloudFront のアクセスログ) のログを、作成から何日後に削除するか (S3 ライフサイクル)。1 以上の整数。 |
| `EndpointMaxEnvironments` | `10` | エンドポイントの実行環境数の上限 (2〜10000。`0` = 上限なし、`1` は不可)。同時に処理できるリクエスト数の上限は `EndpointMaxEnvironments × MaxConcurrencyPerEnvironment`。DB の接続数とコストの上限にもなる。 |
| `EndpointRateLimit` | `-1` | エンドポイントの 1 秒あたりのリクエスト数の上限。100〜1000 (100 刻み)、2000〜10000 (1000 刻み)。`-1` = 上限なし、`0` = 新しいリクエストをすべて拒否 (緊急停止用)。対応する値はリージョンによって異なる場合がある。 |
| `NodeEnv` / `TimeZone` | `production` / `Asia/Tokyo` | `NODE_ENV` と `TZ` 環境変数。 |
| `AcmCertificateArn` | (サンプル) | CloudFront 用の ACM 証明書 (`us-east-1`)。空にすると `*.cloudfront.net` を使う。**サンプルなので上書きする。** |
| `DistributionCNAME` | `app1.example.com` | 独自ドメイン。空にすると Alias なし。 |
| `AppOrigin` | `https://app1.example.com` | アプリの公開 URL。環境変数 `APP_ORIGIN` になる。 |
| `SessionSecret` | (必須) | Session Cookie の暗号化・署名用の鍵 (64 桁の 16 進数)。環境変数 `SESSION_SECRET` になる。 |
| `DSQLStackName` | (必須) | 1 のスタック名。 |
| `DSQLClusterUser` | `app_user` | アプリが使う DB ユーザー。 |

アプリ固有の環境変数は、`2-lambda-webfuction.yml` の `EnvironmentVariables` に追加する。値は空文字にできない。

---

## 4. アプリ実装メモ (Next.js)

### 4-1. 待ち受けポートと起動ラッパー

Web Function のアプリは、環境変数 `AWS_LAMBDA_HTTP_ENDPOINT` で指定された host:port で待ち受ける。`PORT` は設定されない。
形式 (`host:port` か URL か) は、実環境で `console.log(process.env.AWS_LAMBDA_HTTP_ENDPOINT)` を出力して確認すること。以下は、両方に対応する例。

Next.js の standalone 出力の `server.js` は、`PORT` と `HOSTNAME` を読む。ZIP のルートに、次の `index.js` を置く。

```js
// index.js (CommonJS。package.json に "type": "module" を付けない)
const raw = process.env.AWS_LAMBDA_HTTP_ENDPOINT ?? "127.0.0.1:3000"; // ローカル開発の既定値
const { hostname, port } = new URL(raw.includes("://") ? raw : `http://${raw}`);
process.env.HOSTNAME = hostname;
process.env.PORT = port;
require("./server.js");
```

- ファイルへの書き込みは `/tmp` のみ可能と想定する (Lambda と同様)。Next.js の画像最適化や ISR のキャッシュを使う場合は、出力先を `/tmp` にするか、機能を無効化する (`images.unoptimized: true`)。
- `/_next/image` はキャッシュされない (既定のビヘイビア)。画像最適化は使わないか、事前に最適化した画像を使う。

### 4-2. Host ヘッダが転送されない

CloudFront は、ビューアの `Host` ヘッダをオリジンに転送しない (転送すると、エンドポイントが 404 を返す)。アプリには、Web Function のエンドポイントのドメインが `Host` として届く。

- **絶対 URL**: リダイレクト、OAuth のコールバック、メールのリンクは、`Host` ではなく環境変数 `APP_ORIGIN` から作る。
  `new URL(path, process.env.APP_ORIGIN)` のようにする。
- **Server Actions**: Next.js は、`Origin` ヘッダと `Host` (または `X-Forwarded-Host`) の一致を検査する。一致しないと、リクエストが拒否される可能性が高い。次のように、許可するオリジンを指定する。
  ```js
  // next.config.js
  module.exports = {
    output: "standalone",
    experimental: { serverActions: { allowedOrigins: ["app1.example.com"] } },
  };
  ```
  実際の挙動は、使う Next.js のバージョンで確認する。

### 4-3. セッション

- Web Function にはセッションアフィニティがなく、リクエストが別の実行環境に届く。メモリ上のセッションは使えない。
- セッションは、DSQL のテーブルに保存する。Cookie には、ランダムなセッション ID だけを入れる (Cookie の上限は約 4 KB)。
- Cookie の属性は `HttpOnly`、`Secure`、`SameSite=Lax`、`Path=/` とし、`Domain` は指定しない。
- 認証ライブラリ (Auth.js など) の DB アダプタを使う場合は、DSQL で使えない SQL の機能 (外部キー制約など) に依存していないか、確認する。
- 単一のドメインで、ページ、API、Server Actions をすべて配信するので、CORS は不要。CSRF 対策は、`SameSite` の Cookie と、`Origin` ヘッダの検証 (Server Actions は自動) で行う。API ルートでは、状態を変えるリクエストの `Origin` を自分で検証する。

### 4-4. DSQL への接続

- DSQL は、IAM 認証トークンをパスワードとして使う。トークンの有効期間は短いので、接続のたびに生成する。
- 接続は、`pg` (node-postgres) と `@aws-sdk/dsql-signer` を使う例。API の詳細は、使うバージョンのドキュメントで確認する。
  ```js
  import { DsqlSigner } from "@aws-sdk/dsql-signer";
  import pg from "pg";

  const hostname = process.env.DSQL_CLUSTER_ENDPOINT;
  const signer = new DsqlSigner({ hostname, region: process.env.DSQL_REGION });

  export const pool = new pg.Pool({
    host: hostname,
    port: 5432,
    database: "postgres",
    user: process.env.DSQL_CLUSTER_USER,          // app_user
    password: () => signer.getDbConnectAuthToken(), // 接続のたびにトークンを生成する
    ssl: true,
    max: 5,
    maxLifetimeSeconds: 600,                       // 長時間の接続を避ける
  });
  ```
- DSQL は、楽観的同時実行制御を使う。同じ行を更新する並行トランザクションは、競合してエラーになることがある (SQLSTATE `40001`)。トランザクションをリトライする処理を入れる。
- `MaxConcurrencyPerEnvironment` の値と、プールの `max` を合わせて、全体の接続数を見積もる。実行環境の数が増えると、接続数も増える。
- 使える SQL の機能と制約は、公式ドキュメントで確認する。

---

## 5. スタックの削除手順

次のバケットは `DeletionPolicy: Delete` で、**中身が残っているとスタックの削除が `DELETE_FAILED` になる**。
コードバケットはバージョニングが有効なので、`aws s3 rm --recursive` だけでは、旧バージョンと削除マーカーが残る。バージョンも含めて空にする (以下の `empty_bucket` は、バージョニング無効のログバケットにもそのまま使える)。

| スタック | バケット (既定名) |
|---|---|
| `2-lambda-webfuction.yml` | `bucket-<AppName>-logs-<AccountId>-<Region>` |
| `0-s3-codebucket.yml` | `bucket-code-<AccountId>-<Region>` (他のプロジェクトと共用している場合は削除しない) |

> **注意**: 以下は元に戻せない。バケット名を必ず確認してから実行する。
> Aurora DSQL のクラスタは、スタックを削除すると、データごと削除される。必要なデータは、先に退避する。
> `1-dsql.yml` のパラメータ `DSQLDeletionProtection` は、既定で `false` (削除できる設定)。本番環境では `true` を推奨する。
> 削除保護 (`DSQLDeletionProtection=true`) を有効にしている場合は、先にそのパラメータを無効にしてスタックを更新してから削除する。

`jq` が必要。

```bash
empty_bucket() {
  local bucket="$1"
  echo "emptying s3://${bucket} (all versions and delete markers)"
  while : ; do
    local out
    out=$(aws s3api list-object-versions --bucket "$bucket" --max-items 1000 --output json \
      --query '{Objects: [Versions, DeleteMarkers][][].{Key: Key, VersionId: VersionId}}')
    if [ "$(echo "$out" | jq '(.Objects // []) | length')" = "0" ]; then
      break
    fi
    aws s3api delete-objects --bucket "$bucket" --delete "$out" > /dev/null
  done
}

export AWS_DEFAULT_REGION=ap-northeast-1   # スタックを作成したリージョン
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
APP_NAME=app1

# 1. アプリ (2) を削除する
empty_bucket "bucket-${APP_NAME}-logs-${ACCOUNT_ID}-${AWS_DEFAULT_REGION}"
aws cloudformation delete-stack --stack-name app1-app
aws cloudformation wait stack-delete-complete --stack-name app1-app

# 2. DSQL (1) を削除する (2 が削除されて、Export が参照されなくなってから)
aws cloudformation delete-stack --stack-name app1-dsql
aws cloudformation wait stack-delete-complete --stack-name app1-dsql

# 3. コードバケット (0) を削除する (最後)
empty_bucket "bucket-code-${ACCOUNT_ID}-${AWS_DEFAULT_REGION}"
aws cloudformation delete-stack --stack-name app1-codebucket
aws cloudformation wait stack-delete-complete --stack-name app1-codebucket
```

削除の間に CloudFront のログが書き込まれて `DELETE_FAILED` になった場合は、もう一度 `empty_bucket` を実行してから、`delete-stack` を再実行する。
