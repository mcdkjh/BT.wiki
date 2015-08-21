## Git 이슈 

#### Push 실패 

프로젝트에 최초 푸시하려는데 아래와 같이 실패가 되었다. 

```
git -c diff.mnemonicprefix=false -c core.quotepath=false push -v --set-upstream origin master:master
POST git-receive-pack (chunked)

fatal: The remote end hung up unexpectedly
fatal: The remote end hung up unexpectedly

error: RPC failed; result=22, HTTP code = 411

Pushing to http://intra.novonetworks.com:8073/p2x/P2XT.git
Everything up-to-date

Completed with errors, see above.
```

원인은 git에서 푸시할 수 있는 사이즈가 1MB로 한정되어 있기 때문. <br>
이를 아래 명령어와 같이 500MB로 늘려준다. 

```
git config http.postBuffer 524288000
```

