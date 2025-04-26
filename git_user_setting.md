# [git] 로컬에서 깃 사용자 설정 하는 방법

## 1. 로컬 사용자 정보 변경 (현재 로컬 저장소에만 적용)
```bash
git config user.name "새 이름"
git config user.email "새 이메일"

```

## 2. 글로벌 사용자 정보 변경 (모든 로컬 저장소 공통)
```bash
git config --global user.name "새 이름"
git config --global user.email "새 이메일"

```

## 3. 현재 로컬 저장소 유저 확인하는 방법
```bash
git config user.name
git config user.email

```