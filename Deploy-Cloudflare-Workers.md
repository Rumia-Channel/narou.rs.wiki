# Cloudflare Workers へデプロイする

`worker_entry/` の `workers-rs` Worker を Cloudflare へ配備する。`worker_entry` は
`fetch` / `scheduled` / `queue` イベントを公開し、core の `narou_rs` (feature `worker-runtime`) と
組み合わせて動く。`SORAHOST` リポジトリ変数が `T` の間はこの CI は止まる
(ワンスイッチの詳細は [[Deployment]])。

## 何ができるか / できないか

- **できる**: DL / 変換 / Web UI / WebSocket 進捗 (`/ws`) / サイト定義の差し替え / ログイン Cookie /
  挿絵 (S3) / queue ジョブの実行・進捗配信・リトライ / cron スケジューラ
- **できない** (実現不能な操作は 501 + 機械可読コード): 外部プロセス系 (`aozoraepub3dir` の jar /
  kindlegen / SMTP / `send` / `mail`)、`narou_rs_login` (ブラウザのある端末で実行→`narou login import`)、
  self-update、`folder` / `browser`、raw HTML / キャッシュの保存 (Worker では保存しない)

## 構成

```
worker_entry/
  src/              Worker の entry (fetch / scheduled / queue)
  wrangler.toml     ローカル開発用の設定 (デプロイには使わない)
  wrangler.<target>.toml   CI が render するテンプレート (develop / production)
  ci/               deploy_worker.py / provision_resources.py / render_config.py ほか
  migrations/       D1 の migration SQL
  public/           build_assets.mjs が焼き込んだ Web UI 静的資産
  build_assets.mjs  src/web/assets → public/ への焼き込み
  tests/run.mjs     ローカルの契約テストランナー
  tests/contract.mjs  HTTP 契約 (health / 認証 / 一覧・ジョブ API / queue 経由 Convert)
```

## 使うリソース

`deploy_worker.py` が target 名から導出して冪等に作る:

| リソース | 名前の規則 | 用途 |
|---|---|---|
| D1 | `narou-rs-<target>` (既定 `narou-rs-develop` / `-production`) | メタデータ・本文・設定 (`DB` binding) |
| Queue | `narou-jobs-<target>` | ジョブの発行 (`NAROU_JOBS` producer) |
| DLQ | `narou-jobs-<target>-dlq` | 上限超過メッセージの退避 |
| Durable Object | `RATE_LIMITER` (`SiteRateLimiter`) | per-site ペーシングを直列化 |
| Durable Object | `PUSH_HUB` (`PushHub`) | WebSocket 配信 hub |
| Secrets Store | `NAROU_SECRETS_STORE_ID` で指す | (b) モードの S3 / トークン・鍵 |

## CI での配備

トリガーは `.github/workflows/platform.yml`:

| きっかけ | GitHub Environment | `NAROU_DEPLOY_TARGET` |
|---|---|---|
| `develop` へ push | `Cloudflare` | develop |
| タグ push (`v*` / 数字始まり) | `Cloudflare` | production (custom domain) |
| 手動 `workflow_dispatch` (target 選択) | `Cloudflare` | 選択した target |

各ジョブは `needs: [native, native-gpl, wasm, worker, worker-contract, license]` で、テストが緑のときだけ動く。
Cloudflare の資格情報が未設定のリポジトリ (fork など) では理由を出してデプロイだけ省略する (テストは走る)。

### GitHub Environments

用途で 2 つに分ける (target では分けない):

- **`Cloudflare`** … Worker デプロイ 2 ジョブ用 (下の secret / var)
- **`CodeSining`** … `release.yml` の Windows 署名。`CERTUM_USERNAME` / `CERTUM_OTP_URI` (secrets)
  と `CERTUM_KEY_ID` (var)。Workers のデプロイからは参照しない

### `Cloudflare` に置く secret

| 名前 | 必須 | 用途と挙動 |
|---|---|---|
| `CLOUDFLARE_API_TOKEN` | 必須 | `wrangler` 用 API トークン。D1 / Queue の provision、`d1 migrations apply --remote`、`deploy` に使う。未設定だと「理由を出してデプロイだけ省略」(ジョブは緑のまま) |
| `CLOUDFLARE_ACCOUNT_ID` | 必須 | アカウント ID。`CLOUDFLARE_ACCOUT_ID` でも動く |
| `SERVICE_DOMAIN` | production 必須 | production の custom domain (ホスト名のみ)。`[[routes]] custom_domain=true` と smoke の宛先に使い、ログと step summary では伏せる |
| `DEVELOP_DOMAIN` | develop 任意 | 同様。未設定なら route を足さず workers.dev で動く |
| `NAROU_ADMIN_TOKEN` | Zero Trust が境界なら不要 | Worker API の Bearer。`--secrets-file` で Worker secret として投入。auth 有効で未設定ならデプロイを失敗させる (fail-closed) |
| `NAROU_RS_LOGIN_KEY` | 任意 | 保存したログイン Cookie の AEAD 鍵。base64。native の `.narou/login.key` と同じ値にすると資格情報を共有できる |
| `NAROU_S3_ACCESS_KEY_ID` / `NAROU_S3_SECRET_ACCESS_KEY` | 任意 | S3 資格情報。`S3_ACCESS_KEY_ID` / `S3_SECRET_ACCESS_KEY` という Worker secret として投入する。未設定なら Secrets Store か `wrangler secret put` で別途投入 |
| `CF_ACCESS_CLIENT_ID` / `CF_ACCESS_CLIENT_SECRET` | 任意 | Access の service token。smoke を custom domain 越しに流す。未設定で Access に弾かれた場合は smoke を省略 |

### `Cloudflare` に置く var

| 名前 | 既定 | 用途と挙動 |
|---|---|---|
| `NAROU_AUTH_REQUIRED` | `true` | `[vars]` に焼き込み、Worker の Bearer 検査を on/off。`false` は Zero Trust 前提 (`NAROU_ADMIN_TOKEN` 不要)。`true` でトークン未設定なら 500 `authentication_not_configured` |
| `NAROU_WORKERS_DEV` | route があれば `false` | workers.dev の開閉。レンダラ専用。Access だけが境界のときに迂回口を残さないため |
| `NAROU_S3_ENDPOINT` | (a) で必須 | `https://…` (query / fragment 不可)。`[vars] S3_ENDPOINT` に焼き込む |
| `NAROU_S3_REGION` | (a) で必須 | 小文字のリージョン名 (例 `us-east-1`) |
| `NAROU_S3_BUCKET` | (a) で必須 | S3 のバケット名規則を検証する |
| `NAROU_S3_PREFIX` | `narou/<target>` | キー前置。**設定しない** (両 target で同じバケットを prefix で共有) |
| `NAROU_SECRETS_STORE_ID` | (b) で必須 | Secrets Store の ID。(b) の共通値 |
| `NAROU_S3_*_SECRET_NAME` (5 つ) | (b) で必須 | 値ではなく Cloudflare 側の secret 名 |
| `NAROU_ADMIN_TOKEN_SECRET_NAME` / `NAROU_RS_LOGIN_KEY_SECRET_NAME` | 任意 | トークン・鍵も Secrets Store に置く。(b) の ID が必要 |
| `NAROU_D1_BASE_NAME` / `NAROU_JOB_QUEUE_BASE` | `narou-rs` / `narou-jobs` | provision が `<base>-<target>` と `<queue>-dlq` を作る。target サフィックスを含めない |
| `NAROU_DEPLOY_URL` | — | smoke の宛先を明示 (workers.dev 以外は伏せる) |
| `NAROU_SMOKE` | `1` | `0` で smoke を省略 |

### S3 の 2 モード (a) 値を GitHub から渡す / (b) Secrets Store に置く

値ごとの対応:

| Worker が読む名前 | (a) GitHub 側 | (b) GitHub 側 | Worker の解決順 |
|---|---|---|---|
| `S3_ACCESS_KEY_ID` | secret `NAROU_S3_ACCESS_KEY_ID` | `NAROU_S3_ACCESS_KEY_ID_SECRET_NAME` | `S3_ACCESS_KEY_ID_STORE` → var → secret |
| `S3_SECRET_ACCESS_KEY` | secret `NAROU_S3_SECRET_ACCESS_KEY` | `NAROU_S3_SECRET_ACCESS_KEY_SECRET_NAME` | 同上 |
| `S3_ENDPOINT` | var `NAROU_S3_ENDPOINT` | `NAROU_S3_ENDPOINT_SECRET_NAME` | 同上 (b では `[vars] S3_ENDPOINT` を空にする) |
| `S3_REGION` | var `NAROU_S3_REGION` | `NAROU_S3_REGION_SECRET_NAME` | 同上 |
| `S3_BUCKET` | var `NAROU_S3_BUCKET` | `NAROU_S3_BUCKET_SECRET_NAME` | 同上 |
| `NAROU_ADMIN_TOKEN` | secret `NAROU_ADMIN_TOKEN` | `NAROU_ADMIN_TOKEN_SECRET_NAME` | 同上 (既定は `--secrets-file` で入れる secret のみ) |
| `NAROU_RS_LOGIN_KEY` | secret `NAROU_RS_LOGIN_KEY` | `NAROU_RS_LOGIN_KEY_SECRET_NAME` | 同上 |

- 選び方は値ごとではなく**モード単位**。`NAROU_SECRETS_STORE_ID` か `NAROU_S3_*_SECRET_NAME` を
  1 つでも設定したら (b) になり、S3 の 5 値は **5 つ揃えて**書く必要がある (欠けると失敗)。
  何も書かなければ全部 (a) (`NAROU_S3_ENDPOINT` / `REGION` / `BUCKET` が必須)
- `NAROU_ADMIN_TOKEN_SECRET_NAME` / `NAROU_RS_LOGIN_KEY_SECRET_NAME` だけは (b) の中でも独立に
  選べる (S3 は (a) のままトークンだけストア、が可能)
- **`wrangler.<target>.toml` に直書きする運用も可** (参考実装の Dantalian はこの形で、`store_id` を
  テンプレートに直書きし、`secret_name` だけ CI から差し込んでいる)。直書きする場合は CI の
  `NAROU_SECRETS_STORE_ID` / `NAROU_S3_*_SECRET_NAME` は設定しない (両方書くとバインディングが
  二重定義になる)
- ストア側の secret 名は自由 (既存のストアをそのまま使える)。`*_SECRET_NAME` に渡すのは名前だけ
- ストア ID / secret 名は `wrangler secrets-store store list` / `wrangler secrets-store secret list <store-id>` で確認できる

### 手で置かない派生値

- `NAROU_DEPLOY_TARGET` … workflow が設定
- `NAROU_D1_DATABASE_NAME` / `NAROU_D1_DATABASE_ID` / `NAROU_JOB_QUEUE` / `NAROU_JOB_DLQ` …
  `ci/provision_resources.py` が算出して `GITHUB_OUTPUT` で渡す

## ローカルで試す

```sh
cd worker_entry
node build_assets.mjs          # public/ を作る (必須)
npx wrangler dev --config wrangler.toml
```

- `.dev.vars` に `NAROU_ADMIN_TOKEN` を置く (無いと起動時に作られる)
- `wrangler.test.toml` は `wrangler.toml` から `[build]` を外した生成物で gitignore 済み
- `tests/run.mjs` が ビルド → ローカル D1 migration → `wrangler dev` → 契約テスト を流す
- ローカルで画面まで見るときは `.dev.vars` に `NAROU_AUTH_REQUIRED=false` を足す (fetch は Bearer を付けられないため)
- `wrangler dev` はアセット `public/` の削除に失敗すると無言で止まる (Windows の EBUSY)。変更後は起動し直す

## デプロイ後の疎通

`NAROU_DEPLOY_URL` (任意) → custom domain → wrangler が報告した URL の順。
custom domain が Access の内側にある場合は service token (`CF_ACCESS_CLIENT_ID` / `CF_ACCESS_CLIENT_SECRET`)
を secrets に置くか `NAROU_SMOKE=0` で smoke を省略する。

## 関連

- [[Deployment]] / [[Environment-Variables]] / [[Deploy-SORAHOST]]
- 詳細な設計・値の一覧: `docs/cloudflare-workers-migration-plan.md` §2.2.8
