CherryPick 4.18.0-beta.1 から yojo-art 1.9.0 へ移行する手順です。Docker Compose 構成での移行を前提とします。

**事前にバックアップを作成し、実際に作業を行う前に別環境での動作試験を行うことを強く推奨します。**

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

## 2. yojo-art 1.9.0 への差し替えと起動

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

## 3. マイグレーションエラーの修正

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

## 注意点

- 4.18.0-beta.1 は `note_schedule` が存在しないため、予約投稿まわりは移行先のマイグレーションで新規作成→削除されます。
- PostgreSQL 18 のまま維持してください(ここからの移行は DB 構成をそのまま流用できます)。
- チャンネルのフォロー管理が変更されるため既存のチャンネルフォローはすべて削除されます

---

## 付記: 経路の途中に Misskey 本家が含まれる場合

上記の手順は、**移行元がはじめから CherryPick であること**を前提としています。もし実際の移行経路が

```
Misskey 本家 → CherryPick 4.18.0-beta.1 → yojo-art 1.9.0
```

のように、途中に **Misskey 本家のバージョンを経由している**場合は、上記の 3 件の修正だけでは不足し、**追加でもう 1 件の手動修正が必要**になります。

### なぜ追加修正が必要か

Misskey 本家と CherryPick は同一プロジェクトからのフォークのため、**同じマイグレーション名でありながら中身が異なる**ケースが存在します。具体的には `Fix1690417561187` というマイグレーションで、

- **Misskey 版**: `renote_muting` と `instance` の index 名を旧名から新名へ変更する
- **CherryPick 版**: `preservedUsernames` の default 値変更のみ(index には触れない)

という別内容になっています。マイグレーション名(タイムスタンプ)が同じであるため、Misskey の段階で一度実行済みとして記録されると、その後 CherryPick を経由しても同名マイグレーションはスキップされ、**index は Misskey 版の新名のまま**残ります。

この状態で yojo-art 1.9.0 側の `Fix1767787474213` が実行されると、旧名 index の DROP を試みて以下のように失敗します。

```
error: error: index "IDX_2cd3b2a6b4cf0b910b260afe08" does not exist
Migration "Fix1767787474213" failed, ...
```

`Fix1767787474213` が作成しようとしている新しい index(`ad` テーブルの `IDX_3fcc2c589eaefc205e0714b99c`、`channel_favorite` テーブルの `IDX_c71faf11f0a28a5c0bb506203c`)は、Misskey 側の `Fix1690417561187` によってすでに作成済みのため、実質的には適用済みとして登録すれば問題ありません。

### 対応(4件目の登録)

事前に対象 index の実在を確認してください。

```bash
docker compose exec db psql -U <POSTGRES_USER> -d <POSTGRES_DB> \
  -c "SELECT indexname FROM pg_indexes WHERE tablename IN ('ad','channel_favorite','instance','renote_muting') ORDER BY tablename;"
```

確認できたら、`migrations` テーブルへの登録 SQL に 4 件目として追加します。

```bash
docker compose exec db psql -U <POSTGRES_USER> -d <POSTGRES_DB> \
  -c "INSERT INTO migrations (timestamp, name) VALUES \
      (1729171469427, 'noteEditHistoryLength1729171469427'), \
      (1734500881453, 'AddQuarantineLimited1734500881453'), \
      (1746361416550, 'UserIpsAdddnsNames1746361416550'), \
      (1767787474213, 'Fix1767787474213');"
```

再起動すれば残りのマイグレーションが実行されます。この経路では最終的に **418 マイグレーション**で起動します(CherryPick 起点のみの場合の 416 件より 2 件多いのは、Misskey 独自マイグレーション `dropGroup1676434944993` / `RevertNoteEdit1696388600237` の残留記録によるものです)。

### 判断の目安

- 移行元が **CherryPick(4.18.0-beta.1 など)そのもの** → 上記「3. マイグレーションエラーの修正」の 3 件のみで OK。
- 移行元が **Misskey 本家を経由している**(DB の生い立ちに Misskey が含まれる)→ `Fix1767787474213` を含めた **4 件**の登録が必要。

見分け方としては、`pg_indexes` で `renote_muting` / `instance` テーブルの index 名を確認し、新名(`IDX_f7b9d338207e40e768e4a5265a` 系)になっていれば Misskey 経由の可能性が高いです。判断に迷う場合は、`migrations` テーブルに `Fix1690417561187` が記録されているかどうかや、DB のこれまでの移行履歴を確認してください。