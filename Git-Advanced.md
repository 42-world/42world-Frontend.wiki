# git 브랜치가 안보이는 경우
```
git remote update
```

# git 다른 브렌치로 이동
```
git checkout <branch_name> # local
git checkout -t origin/develop # remote
```

# git 브렌치 제거
```
git branch -d <branch_name>
git branch -D <branch_name> # force remove -> 이걸 정말 많이 사용할 거다.
```

# git rebase
```
git checkout issue3
git rebase main
git rebase --continue
```

# git 취소
https://gmlwjd9405.github.io/2018/05/25/git-add-cancle.html

## git commit message 수정
`git commit --amend`

