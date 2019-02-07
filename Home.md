# 色々メモ用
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