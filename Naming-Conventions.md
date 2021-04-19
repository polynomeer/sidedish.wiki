# Naming Conventions

## Issue Convention

`[BE|iOS] {요구사항 제목 or 구현할 기능의 제목}`

- example : `[BE] Spring Data JDBC를 통한 데이터베이스 연동`
- example : `[iOS] Main UI 구현`
- example : `[BE,iOS] 공통 내용`

## Branch Convention

`{developer type}/{branch header}/{issue number}/{short description}`

- example : `be/feature/1/card`
- example : `ios/feature/2/card`

## Commit Convention

`{commit header}: {commit title} (#{issue number})`

- commit header rule
    - feat : 새로운 기능에 대한 커밋
    - fix : 버그 수정에 대한 커밋
    - build : 빌드 관련 파일 수정에 대한 커밋
    - chore : 그 외 자잘한 수정에 대한 커밋
    - ci: CI 관련 설정 수정에 대한 커밋
    - perf: 코드 성능 개선에 대한 커밋
    - docs : 도큐먼트에 수정에 대한 커밋
    - style : 코드 문법 또는 포맷에 대한 수정에 대한 커밋
    - refactor : 코드 리팩토링에 대한 커밋
    - test : 테스트 코드 수정에 대한 커밋

- example : `feat: Add Card create logic (#12)`

본문은 최대한 상세하게 한글로 작성하도록 한다.