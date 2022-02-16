**1週間に一度、定期的にタグづけ（＆release）する方針とする**

# major updateの場合
- DESCRIPTIONのバージョン番号を変更 & devtools::check() & commit to dev
- 関連するREADMEの編集（frasyr, frasyr_tool, main）
- 対応するfrasyr_toolのdevも更新（0do_all.rに対応するリリースバージョンを記載）
- frasyrのdev版をdevtools::load_all()して動くかどうか確認（本当はinstall_github("ichimomo/frasyr@dev")のほうが良い）
- frasyr、frasyr_toolをmasterにアップ
- git tag -a "tagname" -m "memo" & git push origin tagname
- github上でtagとreleaseを関連づけ（必要か？）
- frasyrの対応するバージョンをインストールし（install_github("ichimomo/frasyr@dev")）たRでfraysr_toolのmasterが問題なく動くかどうかをテスト

# minor updateの場合（最低限のコマンド）
タグ付けをしていくのが重要なので，思いついたときにどんどんタグづけしていくことにする．単純更新の場合は，一番下の数字だけ単純に足していけばよい
- バージョンをv2.2.0.01　から　v2.2.0.02　にあげる場合；DESCRIPTIONのバージョン番号v2.2.0.02に変更、チェック（devtools::check()）、devにDESCRIPTIONなどをコミット（commit to dev）
- gitでのタグづけ；git tag -a "v2.2.0.02" -m "Routine update"  & git push origin v2.2.0.02
- github上でtagとreleaseを関連づけ（メモなし）
