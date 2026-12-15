---
name: skill-lock-update
description: この dotfiles で GitHub スキルの追加・更新・削除後に ~/.agents/.skill-lock.json を手動同期し、復元対象と chezmoi の差分を検証する。自作スキルやプロジェクト用 skills-lock.json は対象外。
---

# GitHub スキルの lock 更新

dotfiles ルートで作業し、適用とコミットは [AGENTS.md](../../../AGENTS.md#chezmoi-の適用) に従う。
home の lock は skills CLI が管理する。source は別の端末でもスキルを復元するための記録で、ハッシュは更新検知に使う。取得するバージョンは固定されない。

## 1. コピー前に差分を確認する

ユーザーが skills CLI で目的の変更を終えたことを確認する。同期依頼だけで全スキルの更新は行わない。
両ファイルの JSON と取得元を確認し、復元に使う項目を比較する。

```sh
src=dot_agents/dot_skill-lock.json
live="$HOME/.agents/.skill-lock.json"
jq -se 'length == 2 and all(.[]; (.skills | type == "object") and
  all(.skills[]; .sourceType == "github" and (.source | type == "string" and length > 0)))' "$src" "$live"
diff -u <(jq -S '.skills | map_values({source, skillFolderHash})' "$src") \
        <(jq -S '.skills | map_values({source, skillFolderHash})' "$live")
```

- ファイル欠落・形式不正・非対応の取得元があればコピーを案内する前に原因を調べる。diff の終了値 1 は差分あり。
- 復元項目が同じなら、日時やエージェント選択だけの変更は同期不要と伝える。
- 差分があれば全体もローカルで比較する。公開リポジトリに含められない情報、意図しない削除、他端末で追加した項目や source の未コミット変更の上書きに注意する。問題があれば該当箇所を伏せて説明し、解消してから進める。

## 2. ユーザーが手動で同期する

端末固有の項目も含めてファイル全体を上書きするため、差分を説明して次の操作をユーザーに案内する。

```sh
cp ~/.agents/.skill-lock.json dot_agents/dot_skill-lock.json
```

## 3. 同期後に検証する

コピー完了を確認してから実行する。

```sh
cmp ~/.agents/.skill-lock.json dot_agents/dot_skill-lock.json
chezmoi managed | grep -Fx '.agents/.skill-lock.json'
chezmoi diff --include=scripts
```

`cmp` は一致、`grep` は該当なしが期待値。復元項目が前回適用時から変われば、差分に install-skills.sh が出る。埋め込まれた一覧を確認し、ユーザーに `chezmoi apply -v` を案内する。

適用後は再度スクリプト差分を確認する。CLI が home の日時を更新しても再コピーは不要。削除した項目は復元対象から外れるが、他端末にインストール済みのスキルは自動削除されない。
