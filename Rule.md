## git commit 메세지 작성법

- `feat(user): login 기능 구현 (#1)` 처럼 `기능(관련 도메인): 내용 (#이슈번호)` 로 작성. (관련 도메인이 많으면 생략 가능)
```bash
feat     | 새로운 기능
fix      | 버그 수정
docs     | 문서 변경
style    | 포맷 변경 (세미콜론, 공백 등)
refactor | 리팩토링 (기능 변경 없이 구조 개선)
test     | 테스트 코드 추가/수정
chore    | 빌드, 설정, 기타 작업
```

- pr merge 할 때는 `chore: merge 'feature/abc' -> 'develop' (#PR번호) - (#연관이슈번호, #연관이슈번호 ... )` 이런식으로 작성

## git branch 명 규칙

- `feature/login` 처럼 `목적/관련기능` 으로 작성