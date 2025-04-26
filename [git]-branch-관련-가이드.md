## 1. 브랜치 생성

```bash
git branch <브랜치명>

```

## 2. 브랜치 전환

```bash
git checkout <브랜치명>

```
- 커밋 상태가 다른 브랜치들은 변경된 내용이 존재한다면 변경된 내용을 commit 하지않으면 다른 브랜치로 전환 할 수 없다.
- 커밋 상태가 같은 브랜치들은 변경된 내용이 존재하고, commit 하지 않아도 다른 브랜치로 전환 할 수 있다.
- 변경 사항을 commit 하고 push 하지 않더라도 다른 브랜치에서는 변경 내용을 확인 할 수 없다.

## 3. 브랜치 생성 및 전환

```bash
git checkout -b <브랜치명>

```

## 4. 현재 브랜치 확인

```bash
git branch

```

## 5. 원격 브랜치와 연결

```bash
git pull origin <원격 브랜치명>     # 
git push -u origin <원격 브랜치명>  #

```
- 원격 브랜치명과 로컬 브랜치명이 달라도 연결되긴 하지만, 통일 하는게 좋다.

## 6. 원격 브랜치 확인

```bash
git branch -r

```

## 7. 로컬 + 원격 브랜치 확인

```bash
git branch -a

```
## 8. 로컬 브랜치 삭제

```bash
git branch -d <브랜치명>  # 병합된 브랜치 삭제
git branch -D <브랜치명>  # 병합되지 않은 브랜치 삭제

```

## 9. 원격 브랜치 삭제

```bash
git push origin --delete <브랜치명>

```