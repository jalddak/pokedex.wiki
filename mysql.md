## 1. mysql 서버 시작
### 자동시작 (백그라운드에서 게속 돌아감. 맥 재부팅 시 자동으로 시작됨)
```
brew services start mysql
```
### 일시적 시작 (터미널 끄면 종료됨)
```
mysql.server start
```

## 2. mysql 서버 접속
```
mysql -u root -p
```

## 3. mysql 서버 종료
### 백그라운드 서버 시작설정한 것 종료
```
brew services stop mysql
```
### 임시 시작 종료 (터미널 세션 종료)
```
mysql.server stop
```