# Open Artifact for Orca

<!-- catalog: {"name":"Open Artifact for Orca","upstream":"https://github.com/JimLiu/open-artifact-orca","types":["plugin"],"agents":[],"category":"visual","verification":"personal","install_mode":"agent-guide","last_reviewed":"2026-12-04"} -->

- **Upstream:** https://github.com/JimLiu/open-artifact-orca
- **Types:** plugin
- **Agents:** —
- **Host:** Orca
- **Verification:** personal (큐레이터의 사용 확인)
- **Install mode:** agent-guide
- **Last reviewed:** 2026-12-04

## Why use it?

Orca 사이드바에서 워크스페이스별 Open Artifact 결과물을 찾아 내장 브라우저 탭으로 열 수 있습니다. 페이지에 남긴 댓글은 결과물을 만든 에이전트에 전달할 수 있습니다.

## Requirements

Orca 1.4.276 이상과 Node.js 22.18 이상이 필요합니다. 에이전트 쪽 [Open Artifact 플러그인 또는 CLI](open-artifact.md)도 필요합니다. 이 플러그인은 로컬 워크스페이스에서 연동합니다. SSH나 WSL의 에이전트는 이 컴퓨터에서 실행하는 Open Artifact 서비스에 연결되지 않습니다.

## Install

Orca의 [플러그인 디렉터리](https://orca.dev/plugins/jimliu/open-artifact-orca)에서 Open Artifact를 엽니다. 커뮤니티 카탈로그의 플러그인 ID는 `jimliu.open-artifact`입니다. Git 소스로 설치할 때는 upstream `JimLiu/open-artifact-orca`를 사용합니다. Orca가 보여 주는 접근 범위를 확인하고 설치를 승인합니다.

## Update

Orca에서 설치한 Open Artifact 항목을 업데이트합니다. 카탈로그 설치는 카탈로그 릴리스를 따르고 Git 설치는 선택한 브랜치·태그·커밋의 갱신 방식에 따릅니다. 권한이 늘어나면 Orca가 다시 승인을 요청합니다.

## Uninstall

Orca의 플러그인 설정에서 Open Artifact 항목을 제거합니다. 에이전트 쪽 플러그인, Open Artifact 데이터와 기존 결과물은 별도로 관리합니다.

## Verify

Orca의 설치 목록에서 Open Artifact를 확인한 뒤 로컬 워크스페이스에서 테스트 산출물을 만듭니다. 사이드바에 나타나는지, Orca 브라우저 탭에서 열리는지, 댓글이 해당 세션에 도착하는지 확인합니다. 큐레이터가 사용 중이라고 확인했습니다. 이번 갱신은 공개 문서와 manifest를 검토했고 설치 및 댓글 전달을 다시 시험하지는 않았습니다.

## Caveats

플러그인은 사용자 계정 권한으로 실행되며 워크스페이스 정보 읽기와 터미널 입력 권한을 요청합니다. 기본값인 `Wake idle agents`를 켜 두면 대기 중인 댓글이 있을 때 작업을 마친 에이전트의 터미널에 정해진 한 줄을 입력합니다. 이 동작은 같은 설정에서 끌 수 있습니다.

## Privacy & Updates

로컬 Open Artifact 서비스와 워크스페이스 및 세션 상태를 주고받습니다. 플러그인 자체 텔레메트리의 송신 내용·기본값·수신자·해제 방법과 백그라운드 업데이트 여부는 미확인입니다. 호스트의 플러그인 업데이트와 Orca 앱 자체의 업데이트는 각각 적용됩니다. 2026-12-04 공개 문서 및 manifest 기준입니다.

## References

- [플러그인 README](https://github.com/JimLiu/open-artifact-orca#readme) · [권한과 설정 manifest](https://github.com/JimLiu/open-artifact-orca/blob/main/orca-plugin.json)
- [Orca 커뮤니티 카탈로그](https://orca.dev/plugins/jimliu/open-artifact-orca)

🤖 본 문서는 AI가 작성했습니다.
