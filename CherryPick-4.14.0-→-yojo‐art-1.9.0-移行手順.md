CherryPick 4.14.0 から yojo-art 1.9.0 へ移行する手順です。Docker Compose 構成での移行を前提とします。

**事前にバックアップを作成し、実際に作業を行う前に別環境での動作試験を行うことを推奨します。**

## 前提

- 移行元: `noridev/cherrypick:4.14.0`
- 移行先: `ghcr.io/yojo-art/cherrypick:1.9.0`
- DB: `postgres:15-alpine`(ボリューム `./db:/var/lib/postgresql/data`)※**そのまま維持**
- Redis: `redis:7-alpine`
- yojo-art 1.9.0 は CherryPick 4.17.0 / Misskey 2025.12.2 ベース

## 1. バックアップ

```bash
# DB をダンプ
docker compose exec db pg_dump -U <POSTGRES_USER> -d <POSTGRES_DB> -Fc > backup_4.14.0.dump

# files / config をコピー
cp -a files files.bak
cp -a .config .config.bak
```
**DBディレクトリをアーカイブファイルなどでバックアップを作成しておくことも推奨します**

## 2. 移行元 CherryPick 4.14.0 を起動して動作確認

通常どおり起動し、管理者アカウントを作成、サーバー設定(インスタンス名など)を行い、任意の投稿を 1 件作成してデータを残します。

```bash
docker compose up -d
```

> 初期セットアップは `/api/admin/accounts/create` + `/api/signin-flow` で行えます。

## 3. web イメージの差し替え(移行前の下準備)

**移行元の 4.14.0 は、起動時に corepack の署名検証エラーで起動できない既知の問題があります。**

起動ログで以下のエラーが出ます。

```
Error: Cannot find matching keyid: {"signatures":[{"sig":"...","keyid":"SHA256:DhQ8..."}],...}
```

これは pnpm の署名鍵が 2025 年にローテーションされたため、旧イメージに同梱の corepack(0.30 系)が最新 pnpm の署名を検証できないことが原因です。回避策として、web サービスの環境変数に `COREPACK_DEFAULT_TO_LATEST=0` を追加します。これにより corepack が「最新版の決定」をスキップし、プロジェクト固定の `pnpm@9.6.0`(旧鍵で署名済み)を使うため検証に成功します。

`compose.yml` の web サービスへ環境変数を追加します。

```yaml
services:
  web:
    image: noridev/cherrypick:4.14.0
    environment:
      COREPACK_DEFAULT_TO_LATEST: "0"   # ← 4.14.0 起動に必要
```

> 移行後に yojo-art 側へ差し替えた場合、この環境変数は不要ですが、付けていても無害です。

起動確認が済んだら、旧 CherryPick の web だけを停止します。**DB・Redis は停止しないでください。**

```bash
docker compose stop web
```

## 4. yojo-art 1.9.0 への差し替えと起動

`compose.yml` の web サービスの `image:` を差し替えます。

```yaml
services:
  web:
    image: ghcr.io/yojo-art/cherrypick:1.9.0   # ← ここを差し替え
    environment:
      COREPACK_DEFAULT_TO_LATEST: "0"          # 任意(あっても無害)
```

起動します。

```bash
docker compose up -d web
docker compose logs -f web
```

起動時に自動で DB マイグレーションが実行されます。

```
330 migrations are already loaded in the database.
411 migrations were found in the source code.
82 migrations are new migrations must be executed.
```

## 5. マイグレーションエラーの修正

以下のエラーで失敗します(フォーク間のマイグレーション名の相違が原因)。

```
error: error: relation "note_schedule" already exists
Migration "Schedulenote1699437894737" failed, error: relation "note_schedule" already exists
```

### 原因

予約投稿用テーブル `note_schedule` を作るマイグレーションの名前がフォーク間で異なります。

| フォーク | ファイル名 | migrations テーブルに記録される名前 |
|---|---|---|
| CherryPick 4.14.0 | `1699437894737-scheduleNote.js` | `ScheduleNote1699437894737` |
| yojo-art 1.9.0 | `1699437894737-schedulenote.js` | `Schedulenote1699437894737` |

タイムスタンプが同一なのに名前が異なるため、yojo-art 側は「未実行」と判断して `note_schedule` を再作成しようとしますが、テーブルは既に存在するため失敗します。

なお、既存の `note_schedule` は cherrypick 版のマイグレーションで作成済みで、列は最終状態(`scheduledAt`)を持ちます。yojo-art 側の 2 マイグレーション(作成 + `expiresAt`→`scheduledAt` リネーム)は、この最終状態に達するための処理なので、両方を適用済みとして登録することで整合します。

### 修正手順

`migrations` テーブルに 2 件を登録します。

```bash
docker compose exec db psql -U <POSTGRES_USER> -d <POSTGRES_DB> \
  -c "INSERT INTO migrations (timestamp, name) VALUES \
      (1699437894737, 'Schedulenote1699437894737'), \
      (1731120026282, 'NotescheduledAt1731120026282');"
```

> 実行前に、対象テーブル/カラムの実在を確認してください。
> ```sql
> SELECT column_name FROM information_schema.columns WHERE table_name='note_schedule';
> -- id / note / userId / scheduledAt の 4 列があることを確認
> ```

### 再起動

```bash
docker compose restart web
docker compose logs -f web
```

残りのマイグレーション(80 件)が実行され、起動します。完了時は `412` マイグレーションになります。

```
412 migrations ...
DONE *	[core boot]	Now listening on port 3000 on http://localhost:3000
```

## 6. 移行後の検証

- `docker compose ps` で web が `healthy` になること
- 移行前の投稿が閲覧できること(`/api/notes/show` でテキスト確認)
- 管理者でログインできること(`/api/signin-flow` で token 取得)
- サーバー名などの設定が保持されていること(`/api/meta` の `name`)
- 不要になった `note_schedule` テーブルがドロップ済みであること(yojo-art 側の `DropScheduleNote` マイグレーションにより削除されます)

## 7. 後片付け

```bash
docker image rm noridev/cherrypick:4.14.0
```

## 注意点

- 予約投稿(スケジュール投稿)は yojo-art では `note_schedule` 方式から新しい方式(`scheduled-post`)に置き換わっており、旧方式のテーブルは移行時に削除されます。旧方式で予約済みの投稿がある場合、移行前に確認してください。
- PostgreSQL は 15 のまま維持してください(18 への変更はデータディレクトリの配置が変わるため、別途データ移行が必要になります)。
