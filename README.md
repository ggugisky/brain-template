# Brain Template

이 템플릿은 개인 LLM 위키 저장소의 초기 구조를 만들기 위한 기준 저장소다.

## 목적

- `brain-first` 규칙으로 답변 전에 저장소 내용을 먼저 확인하게 한다.
- raw data, wiki, reference를 분리해 누적 지식을 안정적으로 관리한다.
- GitLab + Obsidian + Momo 동기화 흐름을 기본 전제로 둔다.
- raw는 즉시 저장하고, wiki는 세션 종료나 안정화 후 승격한다.

## 초기 사용 순서

1. 개인 GitLab 저장소를 생성한다.
2. 이 템플릿 구조를 복사하거나 clone 한다.
3. `raw/`, `wiki/`, `reference/`, `index.md`, `log.md`를 개인 저장소에 반영한다.
4. Obsidian으로 저장소 루트 폴더를 Vault로 연다.
5. Momo가 답변 전에 `index.md`와 관련 위키를 먼저 검색하도록 설정한다.

## 권장 디렉터리

- `raw/`: 원문, 링크, 초안, 메모
- `wiki/`: 정리된 위키
- `reference/`: 고정 참고문서
- `index.md`: 전체 인덱스
- `log.md`: 변경 이력
