# stow

`stow` は Git の作業ディレクトリで使う個人用スキルを、その外に保存します。
スキルは自分の GitHub リポジトリで管理し、ローカルにチェックアウトした場所を保存先にします。
対象リポジトリごとに `<owner>/<repo>/` ディレクトリを用意します。
`stow` は GitHub 形式の `origin` URL から所有者とリポジトリ名を読み取ります。
リモートがない場合や別の名前を使う場合は `--repo OWNER/REPO` で指定してください。

この TypeScript 製 CLI は各エージェントがプロジェクトのスキルを探す場所に個人用スキルをリンクします。
各スキルには `<name>/SKILL.md` が必要で、先頭の YAML フロントマターにディレクトリ名と一致する `name` と説明文 `description` を記述します。
`references/` も追加できます。

オーバーレイ（個人用スキルの保存領域）の内容やホスト用のリンクは、対象プロジェクトにコミットしないでください。
オーバーレイはユーザー個人のもので、別のスキル用リポジトリに置きます。

## 個人用スキルのリポジトリを用意する

Node.js `^22.23.4`、`^24.22.1`、`>=26.12.1` のいずれかをインストールし、続いて CLI をインストールします。

```sh
npm install --global @meganemura/stow
stow --help
```

## コーディングエージェントに設定を依頼する

シェルのショートカットを使えるホストでは次を実行します。

```text
!stow agent-instructions
```

グローバルにインストールせずに実行することもできます。

```text
!npx --yes @meganemura/stow agent-instructions
```

この手順ではエージェントが CLI の有無を確認し、なければグローバルにインストールします。
失敗しても npx で作業を続けられます。

Bun を使う場合は `bunx --bun @meganemura/stow agent-instructions` で同じパッケージを実行できます。
通常の `stow` と `npx` は Node を使います。
Bun による速度の向上は処理内容によって異なります。

それ以外の場合はエージェントのターミナルで `stow agent-instructions` を実行し、出力をエージェントに渡します。
このコマンドは手順と現在の設定を表示するだけで、ファイルは変更しません。
エージェントは手順に沿ってホストを設定し、保存方法を説明して、役立ちそうな個人用スキルを提案します。
新しいスキルを作るか、既存のものを取り込むか、追加しないかを選べます。
ファイルが追加される前に保存先のリポジトリも選べます。
出力に作業手順とスキルの形式が含まれるので、エージェントがこの README を読む必要はありません。

## 保存先を自分で設定する

自分の GitHub にスキル用リポジトリを作成し、ローカルにクローンします。
次の例では `alice/weather-app` と `bob/recipe-api` 用のスキルを保存します。
最初のディレクトリは GitHub の所有者名、その下はリポジトリ名です。

```text
private-skills/
  skills/
    alice/
      weather-app/
        my-skill/
          SKILL.md
          references/
    bob/
      recipe-api/
        another-skill/
          SKILL.md
```

保存用ディレクトリを作る前に設定を作成します。

```sh
stow init --skills-dir ~/src/private-skills/skills --agents codex,claude-code,cursor
```

`init` は任意のディレクトリで実行できます。
次の内容で `~/.stow/config.json` が作成されます。

```json
{
  "agents": ["codex", "claude-code", "cursor"],
  "skillsDir": "~/src/private-skills/skills"
}
```

`skillsDir` には絶対パスまたは `~/` で始まるパスを指定できます。
オプションなしで `stow init` を実行すると、使用前に編集できる設定ファイルが作成されます。
スキル保存用のディレクトリは作成せず、既存の設定も上書きしません。
設定の変更は `~/.stow/config.json` を編集します。
相対パスの基準は常に `~/.stow/` です。
`skillsDir` を省略すると `~/.stow/skills` が使われます。
この既定のパスからスキル用リポジトリへのシンボリックリンクを張る方法もあります。

```sh
mkdir -p ~/.stow
ln -s ~/src/private-skills/skills ~/.stow/skills
```

このコマンドは `~/.stow/skills` がまだ存在しない場合に使います。
すでにスキルがある場合は先にスキル用リポジトリへ移してください。
同じパスにシンボリックリンクを作れば、既存のホスト用リンクから移動後のスキルにアクセスできます。

対象ごとにスキル用リポジトリを分ける場合は、対象のオーバーレイディレクトリにリンクを張ります。

```text
weather-app-skills/
  skills/
    my-skill/
      SKILL.md
```

```sh
mkdir -p ~/.stow/skills/alice
ln -s ~/src/weather-app-skills/skills ~/.stow/skills/alice/weather-app
```

この構成では `skillsDir` を省略し、各スキル用リポジトリを対象プロジェクトの外に置きます。
`alice/weather-app` のディレクトリリンクで、その GitHub リポジトリに対応するスキルの保存先を指定します。

## ホストがスキルを検出する場所を設定する

| エージェント | 作業ディレクトリ内の検索先 | 呼び出し方 |
| --- | --- | --- |
| Claude Code | `.claude/skills/<name>` | `/name` |
| Codex | `.agents/skills/<name>` | `$name` または `/skills` |
| Cursor | `.agents/skills/<name>` | `/name` |
| Antigravity | `.agents/skills/<name>` | `/name` |
| pi | `.agents/skills/<name>` | `/skill:name` |
| Gemini CLI | `.agents/skills/<name>` | スキルを指定して依頼。`/skills list` で一覧表示 |
| GitHub Copilot | `.agents/skills/<name>` | `/name` |
| OpenCode | `.agents/skills/<name>` | スキルを使うように依頼 |
| Devin Desktop | `.agents/skills/<name>` | `@name` |

Claude Code 以外の対応ホストは `.agents/skills` を共有します。
設定に使える識別子は `claude-code`、`codex`、`cursor`、`antigravity`、`pi`、`gemini-cli`、`github-copilot`、`opencode`、`devin-desktop` です。
たとえば `stow init --agents antigravity,pi` は両方のホストを選択し、共有ディレクトリにスキルごとにリンクを 1 つ作成します。
公式資料、各ホスト固有のパス、再読み込みコマンド、シンボリックリンクの検証結果は[ホストの調査資料](https://github.com/meganemura/stow/blob/main/docs/additional-hosts.md)を参照してください。
CLI テストではリンクと Git の除外設定を検証しますが、各ホストの UI やスキルの起動は検証しません。
Devin Desktop の設定は現行の資料に基づいており、古い Windsurf クライアントでは異なる場合があります。
設定ファイルがない場合、`stow` はスキルを保存するだけでリンクを作りません。
コマンドメニューに表示するにはホストがリンク先をスキャンする必要があり、開いているセッションでは一覧の再読み込みが必要な場合があります。

## 使い方

`stow --help` で設定方法、作業手順、コマンド、スキルの形式を確認できます。

開発時はこのリポジトリで `bun run build` と `bun link` を実行して `stow` をローカルコマンドとして使えるようにします。
`bun test` は CLI のテストを実行します。
`bun run test:scenarios` はビルド済みの `dist/cli.js` を使い、`features/` にある取り込みと削除の手順を nukadoko のシナリオとして実行します。
準備ができたら `origin` が設定された対象リポジトリで stow を実行します。

生成したスキルを非公開で管理するには、設定済みホストの検索先から取り込みます。

```sh
stow adopt .agents/skills/my-skill
stow list
stow remove my-skill
```

`adopt` はスキルをオーバーレイにコピーし、元のディレクトリをシンボリックリンクに置き換えます。
ホスト固有のパスや旧形式のパスから取り込む場合、リンクは選択した共有の検索先に作成します。
たとえば `stow adopt .pi/skills/my-skill` は `.agents/skills/my-skill` を作成し、元のディレクトリを削除します。
ホスト固有のパスは設定済みのホストに限って使えます。
一覧は `stow --help` で確認できます。
`skillsDir` を指定した場合、コピー先はスキル用リポジトリ内です。
他の設定済みホストの検索先にもリンクを作成します。
各リンクだけを対象とするパターンを Git の `info/exclude` に追加するので、通常の `git status` や `git add` には現れません。
除外設定は未追跡ファイルにしか効かないため、追跡済みのスキルは取り込めません。
除外したリンクも `git add -f` で強制的に追加できます。

別のディレクトリにあるスキルを使う場合や別の作業ディレクトリでリンクを復元する場合は、次のようにします。

```sh
stow add /path/to/my-skill
stow add /path/to/another-skill --link
stow
```

`add` はスキルをオーバーレイにコピーし、設定済みホスト用のリンクを作成します。
`add --link` はコピーの代わりに元のスキルへのリンクを作ります。
`add` と `adopt` はオーバーレイに同名の項目がある場合やホストのスキルと競合する場合に処理を中止します。
コマンドを省略すると `stow` は `sync` を実行し、現在の作業ディレクトリのリンクを更新します。
エージェント設定を変更したら `stow sync` を実行してください。
無関係なホストのスキルは変更されません。

リンクされたスキルはどちらの作業ディレクトリから編集しても同じファイルに反映されます。
スキルの変更はスキル用リポジトリで通常どおりコミットし、プッシュしてください。
`stow` はローカルのファイルだけを変更し、クローン、コミット、プル、プッシュは行いません。
別のマシンで新しいスキルをプルしたら、対象プロジェクトで `stow` を実行してリンクを作成します。

`remove` はオーバーレイの項目を削除し、現在の設定にかかわらず既知のホストのパスをすべて調べます。
オーバーレイを Git で管理している場合、削除はスキル用リポジトリの変更として表示されます。
その項目を指すリンクと stow が追加した除外設定は削除しますが、オーバーレイ内のシンボリックリンクが指す元のディレクトリは残します。
同じリポジトリの別の作業ディレクトリにリンク切れが残った場合は、そこで `stow sync` を実行して取り除きます。

`path` はオーバーレイのパスを表示し、`path --mkdir` は先にディレクトリを作成します。
`open` はオーバーレイを作成してパスを表示します。
`init` はユーザー設定を作成してパスを表示します。
`list` はスキル名を一覧表示します。
対象リポジトリを選ぶコマンドでは `--repo OWNER/REPO` が使えます。

開発とテストには Bun 1.4.2 以降を使います。
テストは `bun test` で実行します。
`bun run build` は npm パッケージに含める Node 互換の JavaScript を生成します。
`npm pack` と `npm publish` は `prepack` スクリプトでこのビルドを実行するため、リリース準備にも Bun が必要です。

パッケージ名は `@meganemura/stow`、コマンド名は `stow` です。
npm パッケージには JavaScript が含まれるので、npm や npx で使う場合は Bun は不要です。
npm の信頼済みパブリッシャー設定とタグの運用は[リリースガイド](docs/releasing.md)を参照してください。

## ホストによるスキル検出の仕組み

`stow` は対象リポジトリを識別し、オーバーレイの各スキルを選択したホストの通常のプロジェクト用検索先にリンクします。
ホストはそこにある `<name>/SKILL.md` をプロジェクト固有のスキルとして検出し、コマンド補完を提供します。
エージェントはこのリポジトリの `stow path` が示す場所からスキルを読み取ってください。
作業ディレクトリやオーバーレイが変わったらホスト側でスキルを再検出する必要があります。

[English](README.md)
