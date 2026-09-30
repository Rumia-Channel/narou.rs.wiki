# Environment-Variables

環境変数・CI の値を **置き場**と**読み手**で整理した一覧。

> **まずここ**: 設定には **CI が使う値** と **アプリが使う値** の 2 系統がある。
> - **CI が使う値** → GitHub の Environment (`SORAHOST` / `Cloudflare`) に置く
> - **アプリが使う値** → SORAHOST はサーバー上の `.env`、Worker は secret / `[vars]` に置く
>
> 手順つきの案内は [[Deploy-SORAHOST]] / [[Deploy-Cloudflare-Workers]] を先に読む。
> このページは「名前が分かっているが、どこに置くか知りたい」ときの索引。

同じ名前でも読み手によって意味が違うものがある (例: `S3_*` は native の環境変数でもあり、
Worker の binding 名でもある) ので、まず置き場で分ける。

## 置き場の分け方

| 置き場 | 読み手 | 例 |
|---|---|---|
| GitHub **Repository variables** | CI の分岐 | `SORAHOST`, `SORAHOST_RELAY_START` |
| GitHub **Environment `SORAHOST`** | `deploy-sorahost.yml` | `SORAHOST_ENDPOINT`, `SORAHOST_TOKEN`, `SORAHOST_*`, `CLOUDFLARE_*` |
| GitHub **Environment `Cloudflare`** | `platform.yml` の worker-deploy-* | `CLOUDFLARE_*`, `NAROU_*`, `SORAHOST_PROXY_*`, `CF_ACCESS_*`, `*_DOMAIN` |
| GitHub **Environment `CodeSining`** | `release.yml` の署名 | `CERTUM_*` |
| SORAHOST サーバー `.env` | `start.sh` → `narou_rs` | `NAROU_WEB_*`, `NAROU_RS_*`, `S3_*`, `NAROU_CONNECTOR_*`, `NAROU_PUBLIC_HOST` |
| Worker secret / `[vars]` | `wrangler deploy` で焼き込み / Worker 実行時 | `NAROU_ADMIN_TOKEN`, `NAROU_RS_LOGIN_KEY`, `S3_*` |
| `.dev.vars` (Worker ローカル) | `wrangler dev` | `NAROU_ADMIN_TOKEN`, `NAROU_AUTH_REQUIRED` |

## 1. リポジトリ変数 (Repository variables)

| 名前 | 値 | 効果 |
|---|---|---|
| `SORAHOST` | `T` / `F` / 未設定 | `T` で SORAHOST 配備を有効にし、Workers CI を止める |
| `SORAHOST_RELAY_START` | `sh start.sh` | リレーの起動コマンドを narou 側に寄せる (同居時だけ) |

## 2. Environment `SORAHOST` (deploy-sorahost.yml)

詳細は [[Deploy-SORAHOST]] §3.2。

| 種類 | 名前 | 必須 | 用途 |
|---|---|---|---|
| secret | `SORAHOST_ENDPOINT` | ✅ | PteWorker のエンドポイント |
| secret | `SORAHOST_TOKEN` | ✅ | `sorahost-cli deploy` の `Authorization: Bearer` |
| secret | `SORAHOST_SMOKE_URL` | 任意 | 配備後の確認先 |
| secret | `CLOUDFLARE_API_TOKEN` | §2-A を使うとき | コネクタ / DNS / Access を作る |
| secret | `CLOUDFLARE_ACCOUNT_ID` | 同上 | アカウント ID |
| secret | `SORAHOST_PUBLIC_HOSTNAME` | 同上 | 公開ホスト名 |
| secret | `SORAHOST_SERVICE_PORT` | 同上 | コネクタの向き先ポート (既定 18080) |
| secret | `SORAHOST_CONNECTOR_NAME` | 同上 | 既定 `narou-sorahost` |
| secret | `SORAHOST_ACCESS_EMAIL` / `_DOMAIN` / `_SESSION` | 同上 | Access の許可範囲・期限 |

## 3. SORAHOST サーバー側 `.env` (アプリ)

詳細は [[Deploy-SORAHOST]] §3.1。`start.sh` が起動時に読み、**既に環境にある値が優先**される。
ひな形は `sorahost/narou.env.example`。

| 名前 | 既定 | 何のため |
|---|---|---|
| `NAROU_WEB_PASSWORD` | (未設定なら自動生成) | basic 認証パスワード。**必須** |
| `NAROU_WEB_USER` | `admin` | basic 認証ユーザ名 |
| `NAROU_ALLOW_NO_PASSWORD` | — | `1` で認証なし起動を許可 |
| `NAROU_RS_ASSET_BACKEND` | — | `s3` で挿絵だけ S3 |
| `S3_ENDPOINT` / `S3_REGION` / `S3_BUCKET` / `S3_PREFIX` | — | S3 接続先 (native の読み名) |
| `S3_ACCESS_KEY_ID` / `S3_SECRET_ACCESS_KEY` | — | S3 資格情報 |
| `NAROU_RS_LOGIN_KEY` | `.narou/login.key` | Cookie 暗号鍵 (base64) |
| `NAROU_RS_MIRROR_FILES` / `NAROU_RS_SECTION_CACHE` / `NAROU_RS_KEEP_TXT` | — | `0` で該当機能を止める |
| `NAROU_RS_LEGACY_YAML` | — | `1` で YAML 管理に戻す |
| `NAROU_RS_EPUB_ENGINE` | — | `lite` / `external` / `auto` |
| `NAROU_RS_APP` / `NAROU_RS_LIBRARY` / `NAROU_RS_PORT` / `NAROU_RS_ENV_FILE` | 自動 | 配置・待受ポート・env パス |
| `NAROU_RELAY` / `SORAHOST_PROXY_KEY` | — | 同じサーバーでリレーも動かす |
| `NAROU_CONNECTOR_TOKEN` / `NAROU_CONNECTOR_TOKEN_FILE` / `NAROU_PUBLIC_HOST` | — | Cloudflare コネクタを起動・公開 Host を固定 |

## 4. Worker (`Cloudflare` 環境 + Worker 実行時)

詳細は [[Deploy-Cloudflare-Workers]]。

### GitHub → CI → Worker の見え方

- `[vars]` … `S3_ENDPOINT` / `S3_REGION` / `S3_BUCKET` / `S3_PREFIX` / `NAROU_AUTH_REQUIRED`
- Worker secret … `NAROU_ADMIN_TOKEN` / `NAROU_RS_LOGIN_KEY` / `S3_ACCESS_KEY_ID` / `S3_SECRET_ACCESS_KEY`
- Secrets Store … `<NAME>_STORE` binding (b モード)
- `env.var` → `env.secret` の順に解決

### Environment `Cloudflare` の secret

| 名前 | 必須 | 用途 |
|---|---|---|
| `CLOUDFLARE_API_TOKEN` | ✅ | `wrangler` 用トークン |
| `CLOUDFLARE_ACCOUNT_ID` (`CLOUDFLARE_ACCOUT_ID` でも可) | ✅ | アカウント ID |
| `SERVICE_DOMAIN` | production | production の custom domain |
| `DEVELOP_DOMAIN` | 任意 | develop の custom domain |
| `NAROU_ADMIN_TOKEN` | Zero Trust が境界なら不要 | Worker API Bearer |
| `NAROU_RS_LOGIN_KEY` | 任意 | Cookie 暗号鍵 (base64) |
| `NAROU_S3_ACCESS_KEY_ID` / `NAROU_S3_SECRET_ACCESS_KEY` | 任意 | S3 資格情報 |
| `CF_ACCESS_CLIENT_ID` / `CF_ACCESS_CLIENT_SECRET` | 任意 | Access service token |

### Environment `Cloudflare` の var

| 名前 | 既定 | 用途 |
|---|---|---|
| `NAROU_AUTH_REQUIRED` | `true` | Bearer 検査の on/off |
| `NAROU_WORKERS_DEV` | route があれば `false` | workers.dev の開閉 |
| `NAROU_S3_ENDPOINT` / `NAROU_S3_REGION` / `NAROU_S3_BUCKET` | (a) で必須 | S3 接続先 |
| `NAROU_S3_PREFIX` | `narou/<target>` | 設定しない |
| `NAROU_SECRETS_STORE_ID` | (b) で必須 | Secrets Store ID |
| `NAROU_S3_*_SECRET_NAME` (5 つ) | (b) で必須 | Cloudflare 側の secret 名 |
| `NAROU_ADMIN_TOKEN_SECRET_NAME` / `NAROU_RS_LOGIN_KEY_SECRET_NAME` | 任意 | ストアに置くとき |
| `NAROU_D1_BASE_NAME` / `NAROU_JOB_QUEUE_BASE` | `narou-rs` / `narou-jobs` | リソース名の接頭辞 |
| `NAROU_DEPLOY_URL` | — | smoke の宛先 |
| `NAROU_SMOKE` | `1` | `0` で smoke 省略 |

## 5. Worker が読む環境変数 (実行時)

`worker_entry` が実行時に参照する値:

| 名前 | 意味 |
|---|---|
| `NAROU_ADMIN_TOKEN` | Bearer 照合 (定数時間比較)。未設定なら 500 `authentication_not_configured` |
| `NAROU_RS_LOGIN_KEY` | Cookie AEAD 鍵。native の `.narou/login.key` と同値で共有できる |
| `NAROU_AUTH_REQUIRED` | `true` で Bearer 必須 (既定)。`false` は Zero Trust 前提 |
| `S3_ENDPOINT` / `S3_REGION` / `S3_BUCKET` / `S3_PREFIX` | S3 接続先 |
| `S3_ACCESS_KEY_ID` / `S3_SECRET_ACCESS_KEY` | S3 資格情報 |
| `NAROU_S3_*_STORE` | Secrets Store 経由のバインディング名 |
| `SORAHOST_PROXY_ENDPOINT` / `SORAHOST_PROXY_KEY` | 取得リレー (fetch を弾くサイト向け) |
| `NAROU_D1_*` / `NAROU_JOB_*` | `provision_resources.py` が算出するリソース名 |

## 6. native (CLI / `narou web`) が読む環境変数

| 名前 | 意味 |
|---|---|
| `NAROU_RS_LEGACY_YAML` | `1` で SQLite を無効化して YAML 管理に戻す |
| `NAROU_RS_EPUB_ENGINE` | `lite` / `external` / `auto` (`convert.epub-engine` を上書き) |
| `NAROU_RS_LOGIN_KEY` | Cookie 暗号鍵 |
| `NAROU_ADMIN_TOKEN` | (Worker 系の値で、native 側では通常使わない) |

## 参照

- [[Deployment]] / [[Deploy-SORAHOST]] / [[Deploy-Cloudflare-Workers]]
- `sorahost/narou.env.example` … `.env` のひな形
- `docs/cloudflare-workers-migration-plan.md` §2.2.8 … Workers CI の全一覧
