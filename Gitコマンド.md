[Home](Home)  
[参考1:Qiita](https://qiita.com/konweb/items/621722f67fdd8f86a017)  
[参考2:www-creators](http://www-creators.com/archives/category/git)
## よく使うgitコマンド
### ブランチを作成する
`git branch "ブランチ名"`  
### 使ってるブランチを変更する
`git checkout "ブランチ名"`  
### ブランチを作成する＆使ってるブランチを作成したブランチに変更する
`git checkout -b "ブランチ名"`  
### ファイルを追加
`git add ファイル名`  
### コミット
`git commit`  
  
変更分を自動で判別してコミット  
`git commit -am "コメント"`  
※-aで自動判別 -mがコミットコメント入力 新規追加ファイルはaddしてないとダメ  
  
直前のコミットを修正  
`git commit --amend`  
※修正前のコミットをプッシュしてしまっていた場合、同じ履歴でコンフリクトが発生  
  
変更分を表示してコミット  
`git commit -v`
### 新規作成したブランチをリモートへプッシュする
git push origin "ブランチ名"`
### 不要になったブランチを削除する
`git branch --delete "ブランチ名"`  
  
マージしたかを気にせず削除  
`git branch -D "ブランチ名"`  
  
リモートのブランチを削除  
`git push --delete origin "ブランチ名"`
### ローカルの変更取り消し
`git checkout .`  
  
新規で追加したファイルもまとめて取り消す  
`git clean -df .`  
  
addを取り消し  
`git reset HEAD .`  
  
commitを取り消し  
`git reset <mode> <commit>`  
modeのデフォルトは--mixed（変更した状態は残したまま）  
commitを指定すると指定したコミットをした状態に戻る  
### 特定のバージョンに戻す
`git checkout <commit> *`  
### 特定のバージョンと比較
`git show <commit> --word-diff=color`  
### コミットメッセージの修正
HEADから2件のコミットメッセージ  
`git rebase -i HEAD~2`  
修正後  
`git commit --amend`  
最後  
`git rebase --continue`
### ログ表示
`git log`  
  
すごいログ  
`git log --graph --name-status --pretty=format:"%C(red)%h %C(green)%an %Creset%s %C(yellow)%d%Creset"`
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
### ブランチの一覧を表示
ローカルのブランチ  
`git branch`  
リモートのブランチ  
`git branch --remote`  
ローカルとリモートの全て  
`git branch --all`  
### ファイル名を変更、移動
`git mv 変更前ファイル名 変更後ファイル名`  
### リポジトリを作成する時
`git init`  
### リモートからリポジトリをコピー
`git clone <リポジトリパス>`