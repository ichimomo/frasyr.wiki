# 利用しているサービス
継続的インテグレーション（CI）サービスの選択肢はいろいろありますが、
frasyr では以下の二つを利用しています:
- Travis CI: https://travis-ci.com
- GitHub Actions: https://github.com/features/actions

# 使い方
CI を駆動するための設定ファイルを GitHub に push しておきさえすれば、あとはコードをpushする度に連携したクラウドサーバー上で処理が走るようになります。

frasyr では、Travis CI も GitHub Action も既に稼働しているので、設定ファイルを編集する必要はほぼ無いでしょう。

## ビルドが壊れたら
ビルドが壊れると、コミット番号の隣に![build_fail](https://user-images.githubusercontent.com/14845847/101297630-3ebb8700-386d-11eb-925d-e05a154ad25e.png)マークが表示されます（[Pull Request から見た場合](https://user-images.githubusercontent.com/14845847/101297869-6eb75a00-386e-11eb-8658-3325635cd179.png)）。
このマークをクリックして当該ビルドのページに飛び、落ち着いてログをみればヒントがあるはずです
（問題のあるコードの行列番号が表示されていることもあります）。
### ビルド結果の見かた
- [Travis CI](https://user-images.githubusercontent.com/14845847/101128865-db9adc00-3643-11eb-9908-73d49bc9d90b.png)
- [GitHub Actions](https://user-images.githubusercontent.com/14845847/101129983-fbcb9a80-3645-11eb-820a-b391acb6e5d8.png)

### ビルド失敗の一例
|ステータス|原因|一例|よくある原因|
|:--|:--|:--|:--|
|`fail` |テスト失敗| [ビルド#825: ログ2298--2303行目](https://travis-ci.com/github/ichimomo/frasyr/builds/205569600#L2298-L2303)|普通のテスト失敗|
|`error`|環境構築失敗、|[ビルド#174: ログ2786--2787行目](https://travis-ci.com/github/ichimomo/frasyr/builds/145320084#L2786-L2787)|`DESCRIPTION`や`NAMESPACE`周りのミス、Git関連の失敗、仮想マシンの不具合など|


ローカルでビルドが成功しているのにクラウドで失敗する場合には以下を参照
|原因|状態|対策|
|:--|:--|:--|
|コミット忘れ|ローカルには必要ファイルがあるが、コミットし忘れているために GitHub 上にファイルがない|コミットしてpush|
|ビルドマシンの不具合|環境構築ができない|エラーメッセージを検索すると、同様のエラーで盛り上がっているIssueなどがヒットする。動向を見守り、解決したらビルドを再トリガー|
|異常なキャッシュが残っている|環境構築ができない|[キャッシュ管理ページ](https://user-images.githubusercontent.com/14845847/101298402-2483a800-3871-11eb-87d1-ace2ee86c804.png)からキャッシュを削除したのち、ビルドを再トリガー|

### 将来的にメンテナンスが必要になる可能性のある項目
- 自動処理を走らせるブランチの指定（コミット`36f8f96`の時点では [`dev`](https://github.com/ichimomo/frasyr/blob/505fc24e631838577f25292b9582725855d28c99/.github/workflows/pkgdown.yaml#L3)）
- ビルドマシン OS や R のバージョンアップ（例えば [PR#526](https://github.com/ichimomo/frasyr/pull/526)のように）

## 付録

### セットアップ

#### GitHub Actions
- 設定ファイル: .github/workflows/foobar.yml を作成（[`usethis::use_github_actions()`で生成可能](https://usethis.r-lib.org/reference/github_actions.html#use-github-actions-)）
- GitHub Actions は GitHub のサービスなのでこれで設定完了

#### Travis CI
- .travis.yml を作成（[`usethis::use_travis()` で生成可能](https://usethis.r-lib.org/reference/ci.html#use-travis-)）
- Travis が GitHub にアクセスすることを許可（cf. https://docs.travis-ci.com/user/tutorial#to-get-started-with-travis-ci-using-github）
- 設定完了
