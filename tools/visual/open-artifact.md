# Open Artifact

<!-- catalog: {"name":"Open Artifact","upstream":"https://github.com/JimLiu/open-artifact","types":["tool","skill","plugin"],"agents":["Claude Code","Codex","Hermes"],"category":"visual","verification":"personal","install_mode":"agent-guide","last_reviewed":"2026-12-04","installers":["skills-cli"]} -->

- **Upstream:** https://github.com/JimLiu/open-artifact
- **Types:** tool, skill, plugin
- **Agents:** Claude Code, Codex, Hermes
- **Verification:** personal (큐레이터의 사용 확인)
- **Install mode:** agent-guide
- **Install via:** Skills CLI (배포 저장소 `JimLiu/open-artifact-skills`, 스킬 `open-artifact`)
- **Last reviewed:** 2026-12-04

## Why use it?

에이전트가 만든 슬라이드, 디자인, 화이트보드, 대시보드와 문서를 로컬 파일로 저장합니다. 브라우저에서 결과물을 편집하고 댓글을 달아 에이전트에 수정 요청을 보내거나 파일로 내보낼 수 있습니다.

## Requirements

에이전트 플러그인에는 Node.js 22.18 이상이 필요합니다. Hermes 플러그인은 Python 3.9 이상도 요구합니다. Orca에서 미리보기 탭과 댓글 전달을 연동하려면 [Open Artifact for Orca](open-artifact-orca.md)를 설치합니다.

## Install

공식 릴리스의 `open-artifact-plugins.zip`을 내려받아 계속 사용할 경로에 풉니다. Claude Code는 압축을 푼 폴더를 로컬 마켓플레이스로 추가하고 `open-artifact@open-artifact`를 설치합니다. Codex는 로컬 마켓플레이스에 폴더를 등록하고 Plugins에서 Open Artifact를 설치합니다. Hermes는 플러그인 폴더 연결·활성화와 댓글 전달 권한에 관해 아래 호스트별 문서를 따릅니다.

스킬만 설치할 때는 공개 배포 저장소 `JimLiu/open-artifact-skills`의 `open-artifact`를 선택합니다. 스킬은 CLI로 로컬 서비스를 호출합니다. 호스트별 플러그인은 각 호스트가 지원하는 도구와 댓글 연동을 추가합니다.

## Update

릴리스 ZIP을 사용했다면 새 ZIP을 받아 호스트별 업그레이드 절차에 따라 연결한 뒤 새 세션에서 버전을 확인합니다. Skills CLI 설치본에는 upstream이 `npx skills update`를 안내합니다.

## Uninstall

호스트에서 Open Artifact 설치 등록을 제거합니다. Skills CLI 설치본은 설치할 때 선택한 에이전트와 범위에서 해당 스킬을 제거합니다. 플러그인과 스킬 등록을 제거할 때 기존 작업 폴더의 산출물과 Open Artifact 상태 데이터는 보존합니다.

## Verify

새 세션에서 Open Artifact 도구 또는 스킬을 확인하고, 작은 문서를 만들어 로컬 미리보기와 댓글 전달을 시험합니다. 큐레이터가 사용 중이라고 확인했습니다. 호스트별 설치·동작을 이번 문서 갱신에서 다시 시험하지는 않았습니다.

## Caveats

Codex에서 댓글 관련 훅은 설치 또는 업데이트 후 별도 승인이 필요할 수 있습니다. 일부 앱은 로컬 페이지를 채팅 카드에 직접 표시할 수 없어 브라우저 열기 경로를 제공합니다.

## Privacy & Updates

산출물과 댓글은 로컬 파일로 저장할 수 있습니다. 원격 사이트를 연결하고 발행하면 선택한 사이트로 산출물이 전송됩니다. 사이트별 자동 발행은 별도로 설정합니다. 자체 텔레메트리의 송신 내용·기본값·수신자·해제 방법과 에이전트 플러그인의 백그라운드 버전 확인·자동 갱신 여부는 미확인입니다. macOS 독립 앱은 기본적으로 GitHub에서 업데이트를 확인하고 자동 다운로드는 선택 사항입니다. 2026-12-04 공개 문서 기준입니다.

## References

- [프로젝트 README 및 시연](https://github.com/JimLiu/open-artifact#readme) · [릴리스](https://github.com/JimLiu/open-artifact/releases)
- [Claude Code](https://github.com/JimLiu/open-artifact/tree/main/plugins/claude-code) · [Codex](https://github.com/JimLiu/open-artifact/tree/main/plugins/codex) · [Hermes](https://github.com/JimLiu/open-artifact/tree/main/plugins/hermes) · [Skills CLI 배포본](https://github.com/JimLiu/open-artifact-skills/tree/main/skills/open-artifact)
- [원격 사이트 연결과 발행](https://github.com/JimLiu/open-artifact/blob/main/docs/connecting-agents.md)

🤖 본 문서는 AI가 작성했습니다.
