### 統合ブランチ
- `dev`：デフォルトブランチ．トピックブランチ上での更新はここへPull Requestを出すこと。
- `master`: バグ修正が全て終わった`dev`をマージしている。（廃止してもいいかもしれない）

### トピックブランチ
- `issue/XXX`: 特定の Issue を解決するときに作成。ブランチが乱立するようなら、[設定](https://github.com/ichimomo/frasyr/settings)から"Automatically delete head branches"に:white_check_mark:するとよい
- `hotfix`: 全統合ブランチにすぐに反映させたい緊急度の高いバグ修正用。`master` から切り、`master`と`dev`に Pull Request を出す。

参考: https://nvie.com/posts/a-successful-git-branching-model/
