# 色々メモ用
## よく使うgitコマンド
### ブランチを作成する
`git branch "ブランチ名"`  
### 使ってるブランチを変更する
`git checkout "ブランチ名"`  
### ブランチを作成する＆使ってるブランチを作成したブランチに変更する
`git checkout -b "ブランチ名"`  
### 新規作成したブランチをリモートへプッシュする
git push origin "ブランチ名"`
### 不要になったブランチを削除する
`git branch --delete "ブランチ名"`  
マージしたかを気にせず削除  
`git branch -D "ブランチ名"`
### ローカルの変更取り消し
`git checkout .`  
新規で追加したファイルもまとめて取り消す  
`git clean -df .`  
addを取り消し  
`git reset HEAD .`  
commitを取り消し  
`git reset <mode> <commit>`  
<mode>のデフォルトは--mixed（変更した状態は残したまま）  
<commit>を指定すると指定したコミットをした状態に戻る  
## たまに使うgitコマンド
### 間違えてpushした内容を取り消す（全てなかったことにする）
直前のコミットを取り消す  
`git reset --hard HEAD^`  
強制的にPushする  
`git push -f origin master`  
取り消したコミットを既にpullしてた人がいた場合、次にpullした時とかにバージョンの不整合が起こる  
  
### 間違えてpushした内容を取り消す（コミットした事実はそのままに戻す）
直前のコミットを打ち消すコミット  
`git revert`  
`git revert HEAD`  
最新をふくめ、過去4つ分のコミットを打ち消す  
`git revert HEAD~3`  
コンフリクトは発生しないのでそのままpush  
`git push origin master`