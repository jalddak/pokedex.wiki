# [git] pr 제출 시 git push flow

## 1. 작업한 브랜치에서 커밋을 한다.
```bash
git add .
git commit -m "커밋 메세지"
```

## 2. (선택사항) 병합할 브랜치로 전환하여 merge 테스트를 한다. 병합이 잘 되는지 사전 테스트
```bash
git checkout <병합할 브랜치명>
git merge <작업한 브랜치명> -m "병합 커밋 메시지"
```
##### 예시
```bash
git checkout -b <develop>
git merge <feature/login> -m "병합 커밋 메시지"
```

## 3. 다시 작업한 브랜치로 돌아와서 push를 한다.

```bash
git checkout <작업한 브랜치명>
git push
```

## 4. 깃허브에 접속해서 해당 커밋에 대한 pr을 작성한다.