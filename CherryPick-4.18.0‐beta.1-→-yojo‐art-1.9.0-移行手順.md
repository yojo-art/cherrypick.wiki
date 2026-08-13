CherryPick 4.18.0-beta.1 から yojo-art 1.9.0 へ移行する手順です。Docker Compose 構成での移行を前提とします。

**事前にバックアップを作成し、実際に作業を行う前に別環境での動作試験を行うことを推奨します。**

## 前提

- 移行元: `noridev/cherrypick:4.18.0-beta.1`
- 移行先: `ghcr.io/yojo-art/cherrypick:1.9.0`
- DB: `postgres:18-alpine`(ボリューム `./db:/var/lib/postgresql`)※**そのまま維持**
- Redis: `redis:7-alpine`
- yojo-art 1.9.0 は CherryPick 4.17.0 / Misskey 2025.12.2 ベース

> 4.18.0-beta.1 の公式 `compose_example.yml` は `postgres:18-alpine` + `./db:/var/lib/postgresql` です。yojo-art の `compose_example.yml` と同じ配置なので、このバージョンからの移行は DB 構成もそのまま流用できます。

## 1. バックアップ

```bash
# DB をダンプ
docker compose exec db pg_dump -U <POSTGRES_USER> -d <POSTGRES_DB> -Fc > backup_4.18.0-beta.1.dump

# files / config をコピー
cp -a files files.bak
cp -a .config .config.bak
```

**DBディレクトリをアーカイブファイルなどでバックアップを作成しておくことも推奨します**

## 2. 移行元 CherryPick 4.18.0-beta.1 を起動して動作確認

通常どおり起動し、管理者アカウントを作成、サーバー設定(インスタンス名など)を行い、任意の投稿を 1 件作成してデータを残します。

```bash
docker compose up -d
```

> 4.18.0-beta.1 のイメージは Node.js 22.15 ベースのため、corepack 回避策は不要です。

動作確認後、**DB・Redis は停止せず** web のみ停止します。

```bash
docker compose stop web
```

## 3. yojo-art 1.9.0 への差し替えと起動

`compose.yml` の web サービスの `image:` を差し替えます。

```yaml
services:
  web:
    image: ghcr.io/yojo-art/cherrypick:1.9.0   # ← ここを差し替え
```

起動します。

```bash
docker compose up -d web
docker compose logs -f web
```

起動時に自動で DB マイグレーションが実行されます。

```
386 migrations are already loaded in the database.
411 migrations were found in the source code.
30 migrations are new migrations must be executed.
```

## 4. マイグレーションエラーの修正

4.18.0-beta.1 では `Schedulenote`(予約投稿テーブル)のマイグレーションは**成功**します。代わりに以下の 3 件が失敗します。

```
error: error: column "noteEditHistory" of relation "note" does not exist
Migration "noteEditHistoryLength1729171469427" failed, ...
```
```
error: error: column "quarantineLimited" of relation "instance" already exists
Migration "AddQuarantineLimited1734500881453" failed, ...
```
```
error: error: column "dnsNames" of relation "user_ip" already exists
Migration "UserIpsAdddnsNames1746361416550" failed, ...
```

### 原因と対応

| 失敗するマイグレーション | 内容 | 対応 |
|---|---|---|
| `noteEditHistoryLength1729171469427` | `note.noteEditHistory` 列を varchar(8192)[] に ALTER | 4.18.0-beta.1 では既に `RemoveNoteEditHistory` で列が削除済み。適用しても無意味のため適用済み登録 |
| `AddQuarantineLimited1734500881453` | `instance.quarantineLimited` 列を追加 | 4.18.0-beta.1 側の `AddInstanceQuarantineLimited`(同 SQL)で追加済みのため適用済み登録 |
| `UserIpsAdddnsNames1746361416550` | `user_ip.dnsNames` 列を追加 | 4.18.0-beta.1 側の `UserIpsAddDnsNames`(同タイムスタンプ・同 SQL、名前の大文字小文字違い)で追加済みのため適用済み登録 |

「カラムが既に存在する」2 件は、追加しようとしているカラムが実在することを確認してから登録してください。

```bash
docker compose exec db psql -U <POSTGRES_USER> -d <POSTGRES_DB> \
  -c "SELECT column_name FROM information_schema.columns WHERE table_name='instance' AND column_name='quarantineLimited';" \
  -c "SELECT column_name FROM information_schema.columns WHERE table_name='user_ip' AND column_name='dnsNames';"
```

### 修正手順

`migrations` テーブルに 3 件を登録します。

```bash
docker compose exec db psql -U <POSTGRES_USER> -d <POSTGRES_DB> \
  -c "INSERT INTO migrations (timestamp, name) VALUES \
      (1729171469427, 'noteEditHistoryLength1729171469427'), \
      (1734500881453, 'AddQuarantineLimited1734500881453'), \
      (1746361416550, 'UserIpsAdddnsNames1746361416550');"
```

### 再起動

```bash
docker compose restart web
docker compose logs -f web
```

残りのマイグレーション(27 件)が実行され、起動します。完了時は `416` マイグレーションになります。

```
DONE *	[core boot]	Now listening on port 3000 on http://localhost:3000
```

## 5. 移行後の検証

- `docker compose ps` で web が `healthy` になること
- 移行前の投稿が閲覧できること
- 管理者でログインできること
- サーバー名などの設定が保持されていること

## 6. 後片付け

```bash
docker image rm noridev/cherrypick:4.18.0-beta.1
```

## 注意点

- 4.18.0-beta.1 は `note_schedule` が存在しないため、予約投稿まわりは移行先のマイグレーションで新規作成→削除されます。
- PostgreSQL 18 のまま維持してください(ここからの移行は DB 構成をそのまま流用できます)。
