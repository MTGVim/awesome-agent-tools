# abtop

<!-- catalog: {"name": "abtop", "upstream": "https://github.com/graykode/abtop", "types": ["tool"], "agents": [], "category": "utilities", "verification": "metadata", "install_mode": "cli", "last_reviewed": "2026-12-02"} -->

> 코딩 에이전트 세션 모니터링 및 프로세스 종료용 터미널 대시보드

- **Upstream:** https://github.com/graykode/abtop
- **Types:** tool (독립 CLI)
- **Agents:** 독립 CLI; Claude Code, Codex CLI, OpenCode 감지
- **Verification:** metadata (상류 문서 확인; 현재 버전 실행 미검증)
- **Install mode:** cli
- **Last reviewed:** 2026-12-02

## Why use it?

토큰·컨텍스트·사용 한도·자식 프로세스와 포트를 모니터링합니다. 선택한 세션 종료(`x`)와 고아 포트 정리(`X`)를 지원하므로 읽기 전용 agent-top을 대신해 복원합니다. 2026-11-24 제외 사유였던 추가 모델 호출 비용은 여전히 고려해야 합니다.

## Requirements

macOS, Linux, Windows 지원. Cargo 설치에는 Rust 도구 체인이 필요합니다. OpenCode 감지에는 sqlite3 CLI가 필요합니다. Hermes 지원은 미확인입니다.

## Install

상류 README에 명시된 Cargo 설치:

```bash
cargo install abtop
abtop
```

플랫폼별 바이너리는 [Releases](https://github.com/graykode/abtop/releases)를 참조합니다. 원격 설치 스크립트는 내용과 권한을 확인한 뒤 승인받아 실행합니다.

## Update

Cargo 설치라면 현재 설치 버전 및 릴리스를 확인한 후 `cargo install abtop`으로 갱신할 수 있습니다. 다른 설치 방식은 해당 배포 경로를 확인합니다.

## Uninstall

Cargo 설치라면 `cargo uninstall abtop`으로 제거합니다. 다른 방식은 설치된 바이너리 경로를 확인합니다. 설정 파일과 `--setup`으로 등록한 훅은 별도로 확인하고 공유 설정은 보존합니다.

## Verify

`abtop --once`로 세션 감지를 확인합니다. 종료 기능은 작업 손실 위험이 없는 별도 테스트 세션에서만 승인 후 검증합니다.

## Privacy & Updates

상류 README(2026-12-02 확인)에 따르면 로컬 파일과 프로세스 정보를 읽으며 세션 요약은 `claude --print`를 통해 API를 호출할 수 있습니다. 라이브러리의 `App::tick_no_summaries()`는 해당 호출을 하지 않지만 일반 TUI에서의 비활성화 방법은 미확인입니다. JSON 출력에는 대화 및 경로 등 민감한 데이터가 포함될 수 있습니다. 별도 텔레메트리, 자동 업데이트·버전 확인 및 해제 설정은 미확인입니다.

## Caveats

종료 기능 사용 시 진행 중인 작업이 중단될 수 있습니다. 대상 세션과 포트를 확인합니다. 이전 큐레이터 관찰상 요약의 추가 토큰 비용과 btop 대비 편익이 문제였으며, 이번 복원은 종료 기능을 우선한 판단입니다. 현재 버전의 실제 동작 및 네트워크는 미검증입니다.

## References

- [Upstream README](https://github.com/graykode/abtop)
- [Releases](https://github.com/graykode/abtop/releases)
