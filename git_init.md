# [git] 로컬 프로젝트를 원격 저장소에 연결 가이드

&nbsp;
## 로컬에 아예 프로젝트가 없고, 원격 프로젝트를 불러오는 경우
```bash
git clone <원격 저장소 URL>

```
---
&nbsp;
## 로컬 프로젝트를 바탕으로 원격 레포지토리를 생성하려는 경우

## 1. Git 초기화
프로젝트 루트 디렉토리에서 Git을 초기화합니다.

```bash
git init

```

## 2. 파일 추가 및 커밋

```bash
git add .
git commit -m "Initial commit"

```

## 3. GitHub 저장소 생성

- GitHub에 접속하여 새 저장소(Repository)를 생성합니다.
- 저장소 이름을 설정하고 Create repository 버튼을 클릭합니다.


## 4. 원격 저장소 연결

```bash
git remote add origin https://github.com/사용자명/저장소이름.git

```

## 5. 원격 저장소로 푸시

```bash
git branch -M main 
git push -u origin main

```
- `git branch -M main`: -M 은 강제로 브랜치명을 바꾸는 것. (로컬에서 초기 브랜치명은 master인 경우가 있는데, 이를 원격 저장소의 main과 이름을 맞추기 위함인 것 같음.)
- `git push -u origin main`: 원격 main 브랜치에 로컬 브랜치를 연결하는 것