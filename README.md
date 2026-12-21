# kachi-adr-archive

[kachi](https://github.com/geonheeryu/kachi)에서 결정이 현행 문서에 반영되어 끝난 ADR을 보관한다.

- 지금 유효한 결정과 대체 관계는 kachi `docs/decisions/README.md`의 ADR 목록에 있다. 이 저장소에는 목록을 두지 않는다.
- 지금 동작은 kachi의 `docs/` 현행 문서를 본다.
- 파일 이름은 kachi에서 쓰던 이름 그대로다.
- 이관할 때 파일 제목 아래에 보관 안내 한 줄을 더한다.
  - 예: `> 보관 기록. 2027-01-10 kachi a1b2c3d에서 이관(PR #60). 지금 유효한지는 kachi의 ADR 목록에서 확인한다.`
- ADR 파일 하나 이상을 더하기만 하는 PR은 `archive-merge` 워크플로가 kachi `main`의 `scripts/harness/archive_pr_check.py`로 대조해 스쿼시 병합한다. 그 밖의 PR은 소유자가 병합한다.
- 이관한 파일에서 고치는 것은 오타와 깨진 링크다. 결정이 바뀌면 kachi에 새 ADR을 쓰고 kachi ADR 목록의 그 행을 고친다.
- 논의는 kachi에서 한다.
