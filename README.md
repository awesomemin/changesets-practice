# Changesets 사용 연습

changesets란 모노레포 프로젝트에서 여러 패키지의 버전을 쉽게 관리할 수 있게 해주는 도구임.

## Changesets 사용 흐름

1. 기능을 변경한다.
2. changeset을 생성한다.
   `pnpm changeset`
3. 터미널에서 릴리즈 대상 및 major, minor, patch 중 선택한다.
   이를 하고나면 `.changeset/*.md` 파일이 생김.
4. 커밋을 한다.
5. changeset을 실제 버전에 반영한다. (`pnpm changeset version`)
   이렇게 하면 각 패키지의 `package.json`의 version이 올라가고, `CHANGELOG.md`가 생기거나 업데이트되고, 3단계에서 생성된 `.changeset/*.md`가 소비(삭제)되거나 상태가 바뀜.
6. 커밋을 한다.
