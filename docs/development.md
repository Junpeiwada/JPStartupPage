# 開発メモ

---

## 目次

- [開発](#開発)
- [手元へのインストール（VSIX）](#手元へのインストールvsix)
- [公開（Marketplace）](#公開marketplace)
- [`activationEvents` が `"*"` である理由](#activationevents-が--である理由)

---

## 開発

```bash
npm install
npm run compile     # TypeScript コンパイル
npm run watch       # 監視コンパイル
```

VSCode でこのフォルダを開いて F5（拡張機能開発ホスト）で動作確認。

## 手元へのインストール（VSIX）

公開前の版を自分の VSCode で試すときに使う。普段使う分は Marketplace から入れる。

```bash
npm run install-local   # コンパイル → VSIX 生成 → この VSCode にインストール（一発）
```

VSCode から実行する場合は ⌘⇧P →「Tasks: Run Task」→「npm: install-local」。
インストール後はウィンドウをリロード（⌘⇧P →「Developer: Reload Window」）すると反映される。

個別に実行したい場合:

```bash
npm run package     # jpstartuppage-x.y.z.vsix を生成
code --install-extension jpstartuppage-*.vsix --force
```

## 公開（Marketplace）

公開・更新の手順とトークンの扱いは [publish.md](publish.md) を参照。README はそのまま Marketplace のページになるので、利用者向けの内容だけを書く。

## `activationEvents` が `"*"` である理由

VSCode は `"*"` を推奨せず警告を出すが、**意図的に選んでいる。戻さないこと。**

一時的に計測コードを仕込んで空ウィンドウ起動〜描画完了を実測した結果:

| 区間 | `onStartupFinished` | `"*"` |
|---|---|---|
| host 起動 → extension.js ロード | 1013 ms | 739 ms |
| ロード → activate（順番待ち） | **866 ms** | **8〜22 ms** |
| 拡張のコード全部 | 104 ms | 107 ms |
| **合計** | **1984 ms** | **869 ms** |

`onStartupFinished` は「他の拡張の後に並ぶ」宣言のため、コードが1行も動く前に約1.9秒を失っていた。`"*"` にすると順番待ちがほぼ消え、**約1.1秒（56%）短縮**。

警告が想定するリスク（重い拡張が全ウィンドウの起動を遅らせる）には該当しない。本体は約6KB、`activate` は即座に戻り、フォルダを開いているウィンドウでは webview すら生成しない。

なお残り時間の85%は「host 起動 → extension.js ロード」（739 ms）で、これは VSCode が extension host を立ち上げて拡張をスキャンし終えるまでの時間。**拡張側からは手が出せないため、コードの最適化はここで打ち止め。**`scanProjects` は76件で 3.5〜5.2 ms しかかかっておらず、最適化しても無意味（実測で確認済み）。
