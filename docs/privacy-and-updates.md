# Privacy, Telemetry & Updates

[한국어 README](../README.md) · [English README](../README.en.md)

> **조사 범위:** 활성 카탈로그 42개(2026-11-26 기준)의 상류 README와 공개 개인정보 처리 안내를 확인했습니다. Autoharness는 2026-11-11 `57a8f4e`의 README·manifest·child 실행 경로와 `src/` 검색을 확인해 복원했으며, Autoharness Codex는 같은 날 `f48cd10`의 README·child 격리·설치 경로를 재검토했습니다. 기존 항목은 2026-11-04에, Savvy Progress 항목은 2026-11-05에 확인했습니다. Engram은 2026-11-11 데일리 셋업 복원 시 상류 README·설치·에이전트 설정·환경 변수 문서를 재확인했습니다. Claude Flightdeck은 2026-11-06 보관했다가 2026-11-10 사용 재개 확인과 upstream 재검토 후 복원했습니다. `jakubkrehel/skills`는 2026-11-10 README·manifest·일부 스킬과 자원을 확인했습니다. 일부 도구는 README 수준에서만 확인했으며, **소스 코드 전체 감사나 실제 네트워크 패킷 검증은 수행하지 않았습니다.** `미확인`은 기능이 없다는 뜻이 아닙니다.

**구분:** 텔레메트리(사용 통계), 버전 확인(업데이트 존재 여부 조회), 자동 업데이트(코드 설치·교체), 정상적인 API/MCP·클라우드 통신은 서로 다릅니다. 상류 문서의 기본값과 해제 방법만 사실로 표기합니다. 일반 에이전트·패키지 매니저가 별도로 만드는 네트워크 요청은 포함하지 않습니다.

| 도구 | 텔레메트리 | 업데이트·버전 확인 | 근거·해제 방법 |
|---|---|---|---|
| [jakubkrehel/skills](../tools/design/jakubkrehel-skills.md) | 자체 통계의 데이터·기본값·수신자·opt-out 미확인 | 자체 버전 확인·자동 갱신 미확인; 설치 관리자 통신과 구분 | 2026-11-10 정적 확인. Figma MCP, 브라우저·연결 서비스 사용은 별도 업무 통신이며 전체 소스 감사는 아님 · [README](https://github.com/jakubkrehel/skills/blob/72bdd6121cd595f47fd21c9f23e374028c9cbacd/README.md) · [afk](https://github.com/jakubkrehel/skills/blob/72bdd6121cd595f47fd21c9f23e374028c9cbacd/skills/afk/SKILL.md) · [build-design](https://github.com/jakubkrehel/skills/blob/72bdd6121cd595f47fd21c9f23e374028c9cbacd/skills/build-design/SKILL.md) |
| [Déjà Vu](../tools/context/deja-vu.md) | 로컬 색인·검색, 별도 LLM 호출 불필요. 비밀 패턴은 색인 시 마스킹(원본 전체 감사 미실시) | 기본 일일 릴리스 확인 있음; `DEJA_OFFLINE=1` 또는 `DEJA_NO_UPDATE_NOTICE=1` 참고 | `deja update`·SSH sync·명시된 임베딩 엔드포인트 등에서는 네트워크 발생 가능. `deja repo add`는 로컬 저장소에 공유 메모 파일 생성 · [원본](https://github.com/vshulcz/deja-vu#privacy) |
| [TigerKit](../tools/workflows/tigerkit.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/MTGVim/tiger-kit) |
| [T3 Code](../tools/workflows/t3-code.md) | 서버 사용 통계 기본 켜짐. `ingest.t3.codes`에 모델·소요 시간·토큰 수 등의 이벤트를 보내고, T3 Connect는 Axiom으로 연결 진단을 전송 | 서버가 로컬 레지스트리 설정으로 버전을 확인. 데스크톱·서버는 앱의 업데이트 버튼 또는 `t3 update`로 갱신. 모바일은 스토어 및 백그라운드 업데이트 | 2026-12-08 문서 확인. 서버 시작 전 `T3CODE_TELEMETRY_ENABLED=false` 또는 `DO_NOT_TRACK=1`을 설정하면 사용 통계와 릴레이 추적이 꺼짐. 모바일 충돌 보고와 연결 진단은 앱에서 각각 설정 · [Telemetry](https://github.com/pingdotgg/t3code/blob/main/docs/user/telemetry.md) · [Updates](https://github.com/pingdotgg/t3code/blob/main/docs/user/updating.md) |
| [Skill Creator](../tools/workflows/skill-creator.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/openai/skills) |
| [Subagent Tuner](../tools/workflows/subagent-tuner.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/Kruhlikau/subagent-tuner) |
| [Autoharness](../tools/workflows/autoharness.md) | 자체 사용 통계 전송은 `src/` 정적 검색에서 찾지 못함; 부재 증명·전체 감사 아님 | 자체 버전 조회는 검색에서 찾지 못함; marketplace 자동 갱신 기본 OFF. manifest `0.5.3` 고정으로 버전 비교만으로는 commit 갱신 누락 가능 | 2026-11-11 `57a8f4e` 정적 확인 및 같은 revision의 사용자 검토 보고. 주 기능은 transcript 일부·스킬 문맥을 `claude -p`로 Anthropic 등 호스트 설정의 모델 서비스에 보내 플랜/API 사용량 소비; 학습을 유지한 통신 opt-out 미확인. 중단하려면 plugin 비활성화·제거. 선택형 `AUTOHARNESS_NOTIFY_CMD`(기본 unset)는 지정 명령으로 실행 기록 전달. commit SHA 대조·보존 재설치는 가이드 참고 · [README](https://github.com/tigerless-labs/autoharness/blob/57a8f4ef9e4d414e64c31c8111a6af882d23375e/README.md) · [child](https://github.com/tigerless-labs/autoharness/blob/57a8f4ef9e4d414e64c31c8111a6af882d23375e/src/autoharness/hook/spawn.py) |
| [Autoharness Codex](../tools/workflows/autoharness-codex.md) | 자체 사용 통계는 `src/` 검색에서 찾지 못함; 독립 정책·opt-out 미확인 | 자체 버전 조회·자동 코드 교체는 검색에서 찾지 못함; 수동 릴리스 설치·source 갱신과 구분 | 2026-11-11 `f48cd10` 정적 확인, 전체 감사 아님. 주 기능은 선택된 transcript·스킬을 `codex exec` 모델 서비스에 보내 Codex 플랜 소비. `AUTOHARNESS_CODEX_AUTO=0`은 자동 queueing만 끄며 수동·기존 작업·호스트 통신 전체 차단 아님. 수신 경로는 호스트 인증·provider 설정에 따름 · [README](https://github.com/arm092/autoharness-codex/blob/f48cd10314c59918b33e5c74442e1d94cc98be53/README.md) · [child](https://github.com/arm092/autoharness-codex/blob/f48cd10314c59918b33e5c74442e1d94cc98be53/src/autoharness_codex/model.py) |
| [Darwin Skill](../tools/workflows/darwin-skill.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/alchaincyf/darwin-skill) |
| [MCP Atlassian](../tools/workflows/mcp-atlassian.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/sooperset/mcp-atlassian) |
| [Next Steps](../tools/workflows/next-steps.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/anthropics/claude-plugins-community) |
| [Skill Seekers](../tools/workflows/skill-seekers.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/yusufkaraaslan/Skill_Seekers) |
| [Code Modernization](../tools/coding/code-modernization.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-modernization) |
| [Codegraph](../tools/coding/codegraph.md) | 기본 활성 | 버전 확인 | 익명 명령·언어 통계. `codegraph telemetry off` 또는 `CODEGRAPH_TELEMETRY=0`/`DO_NOT_TRACK=1`. 버전 확인은 `CODEGRAPH_NO_UPDATE_CHECK=1` · [원본](https://github.com/colbymchenry/codegraph/blob/main/TELEMETRY.md) |
| [Ponytail](../tools/coding/ponytail.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/dietrichgebert/ponytail) |
| [Agent Usage Guard](../tools/context/agent-usage-guard.md) | 네트워크 요청 없음 명시 | 미확인 | 원본 README 기준 자체 네트워크 요청·추가 프로세스 없음 · [원본](https://github.com/rbartoli/agent-usage-guard) |
| [Cache Tax](../tools/context/cache-tax.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/karanb192/cache-tax) |
| [Chrome DevTools MCP](../tools/browser/chrome-devtools-mcp.md) | 기본 활성 | 버전 확인 | `--no-usage-statistics` 또는 `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS=1`; 업데이트 확인은 `CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS=1` · [원본](https://github.com/ChromeDevTools/chrome-devtools-mcp#usage-statistics) |
| [Cua](../tools/browser/cua.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/trycua/cua) |
| [AgentsView](../tools/ui/agentsview.md) | 기본 세션 아카이브는 로컬, 외부 기능은 선택 | 미확인 | 로컬 SQLite에 세션 보관. 클라우드 채팅 동기화, 원격 내보내기, 선택적 임베딩/시맨틱 검색은 설정에 따라 외부 전송 가능. 자동 업데이트 동작은 설치 방식별 추가 확인 필요 · [원본](https://github.com/kenn-io/agentsview) |
| [Claude Code Filetree](../tools/ui/claude-code-filetree.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/data-goblin/claude-code-filetree) |
| [Claude Code Mods](../tools/ui/claude-code-mods.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/hamzafer/claude-code-mods) |
| [Claude Code Paste Preview](../tools/ui/claude-code-paste-preview.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/alan890104/claude-code-paste-preview) |
| [Claude HUD](../tools/ui/claude-hud.md) | 미확인 | 마켓플레이스 자동 갱신 선택 | Claude Code 서드파티 마켓플레이스 자동 갱신은 기본 비활성. 자체 텔레메트리 여부는 README에서 확인되지 않음 · [원본](https://github.com/jarrodwatts/claude-hud) |
| [Claude Image View](../tools/ui/claude-image-view.md) | 네트워크 요청 없음 명시 | 미확인 | 원본 README 기준 이미지 처리는 로컬에서 수행하고 자체 네트워크 요청 없음 · [원본](https://github.com/jarrodwatts/claude-image-view) |
| [Prompt Rail](../tools/ui/prompt-rail.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/oikon48/prompt-rail) |
| [Claude Flightdeck](../tools/ui/claude-flightdeck.md) | 자체 네트워크 요청 없음 명시; 세션 상태에만 요약 보관 | 자체 버전 확인·자동 갱신 정책 미확인; 호스트·마켓플레이스 갱신과 구분 | 2026-11-10 README 정적 확인. 자체 요청이 없다는 설명 기준 별도 송신 대상·opt-out은 해당 없음. 실행 감사는 아님 · [원본](https://github.com/scasella/claude-flightdeck/blob/bf433171558f63a2fef46e8b92560968b2033e4f/README.md#what-it-can-reach) |
| [Subagent Monitor](../tools/ui/subagent-monitor.md) | 세션 이벤트·대화 기록을 읽어 패널에 표시; 자체 텔레메트리·송신 대상·opt-out 미확인 | 공식 수동 플러그인 갱신; 자체 버전 확인·자동 갱신 미확인 | 2026-11-17 README·manifest·hook 정적 검토, 실행 감사 미수행 · [원본](https://github.com/blogchik/subagent-monitor#how-it-works) |
| [Savvy Progress](../tools/ui/savvy-progress.md) | 미확인 | 미확인 | 플러그인 README·매니페스트에 자체 텔레메트리·자동 버전 확인 정책이 명시되지 않음. 없다고 단정할 수 없으며, Claude Code 및 마켓플레이스의 통신은 별개 · [원본](https://github.com/JohnnyVizz/claude-kit/blob/main/plugins/savvy-progress/README.md) |
| [Archify](../tools/visual/archify.md) | 구성별 확인 필요 | 버전 확인(일부 설치형) | 일부 설치 경로는 신규 버전 안내를 위한 확인 수행. Hermes 스킬 통합은 원본에서 텔레메트리 없음을 명시하나 모든 배포 방식에 일반화할 수 없음 · [원본](https://github.com/tt-a1i/archify) |
| [Frontend Slides](../tools/visual/frontend-slides.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/zarazhangrui/frontend-slides) |
| [Prismantis](../tools/visual/prismantis.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/NahumLitvin/prismantis) |
| [Open Artifact](../tools/visual/open-artifact.md) | 자체 텔레메트리의 송신 내용·기본값·수신자·해제 방법 미확인 | 에이전트 플러그인의 백그라운드 갱신 미확인. macOS 독립 앱은 기본 GitHub 버전 확인, 자동 다운로드 선택 | 2026-12-04 문서 확인. 기본 로컬 저장, 사이트 연결 후 발행 시 선택 사이트로 전송 · [README](https://github.com/JimLiu/open-artifact#readme) · [원격 연결](https://github.com/JimLiu/open-artifact/blob/main/docs/connecting-agents.md) |
| [Open Artifact for Orca](../tools/visual/open-artifact-orca.md) | 자체 텔레메트리의 송신 내용·기본값·수신자·해제 방법 미확인 | Orca 플러그인 업데이트 사용. 백그라운드 확인·자동 갱신 미확인 | 2026-12-04 문서와 manifest 확인. 로컬 Open Artifact 서비스와 워크스페이스 및 세션 상태를 주고받음 · [README](https://github.com/JimLiu/open-artifact-orca#readme) · [manifest](https://github.com/JimLiu/open-artifact-orca/blob/main/orca-plugin.json) |
| [Figma Desktop MCP](../tools/design/figma-desktop-mcp.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://developers.figma.com/docs/figma-mcp-server/local-server-installation/) |
| [Open Design](../tools/design/open-design.md) | 미확인 | 미확인 | 로컬 실행과 외부 클라우드·BYOK 경로가 공존. 선택한 모델/클라우드 요청은 외부 서비스로 전송됨 · [원본](https://github.com/nexu-io/open-design) |
| [OpenShip](../tools/utilities/openship.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/oblien/openship) |
| [ni](../tools/utilities/ni.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/antfu-collective/ni) |
| [Peon Ping](../tools/utilities/peon-ping.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/PeonPing/peon-ping) |
| [abtop](../tools/utilities/abtop.md) | 로컬 데이터 수집; 요약 시 `claude --print` API 호출 및 토큰 소비 가능. 별도 텔레메트리 미확인 | 자동 업데이트·버전 확인 및 해제 설정 미확인 | JSON에 대화·경로 등 민감 정보 포함 가능. 라이브러리 `tick_no_summaries()`는 추가 모델 호출 없음; 일반 TUI 해제 방법 미확인 · [원본](https://github.com/graykode/abtop) |
| [MartLLM](../tools/visual/martllm.md) | 자체 통계 클라이언트 미확인; 도구 호출·API 호출 시 키가 붙은 요청이 게이트웨이와 모델 판매자로 전달 | 원격 서버라 로컬 자동 갱신 없음; 버전 확인·opt-out 설정 미확인 | 호출하지 않으면 전송 없음. 마켓플레이스라 수신 판매자는 모델·오퍼에 따름. 실패 호출은 과금 없다고 상류가 밝힘 · [MCP 문서](https://martllm.com/docs/mcp) · [가격](https://martllm.com/llm-api-pricing) |
| [Stats](../tools/utilities/stats.md) | 없음 명시 | 버전 확인 | 텔레메트리·분석 없음. 업데이트 확인과 공인 IP 조회를 위한 외부 API 사용 · [원본](https://github.com/exelban/stats#external-api) |
| [Vorssaint Utils](../tools/utilities/vorssaint-utils.md) | 없음 명시 | 버전 확인 | 분석·추적 없음. 업데이트 확인, 속도 테스트, Homebrew, 선택적 온라인 기능은 네트워크 사용 · [원본](https://github.com/vorssaint/vorssaint-utils/blob/main/docs/PRIVACY.md) |
| [Yazi](../tools/utilities/yazi.md) | 미확인 | 미확인 | 상류 README에서 명시적 정책을 확인하지 못함. 설치 전에 원본 설정·코드·네트워크 동작 재확인 필요 · [원본](https://github.com/sxyazi/yazi) |
| [Mole](../tools/utilities/mole.md) | 사용 통계 전송·수신처·opt-out 미확인 | `mo update` 수동 업데이트 지원; 자동 버전 확인·자동 설치 기본값 및 해제 방법 미확인 | 2026-11-26 상류 README 확인. `MO_NO_OPLOG=1`은 로컬 작업 로그만 비활성화하며 텔레메트리 설정이 아님 · [원본](https://github.com/tw93/Mole) |

## 실무 점검 절차

1. 설치하려는 정확한 패키지·버전·배포 방식을 확인합니다. 같은 도구라도 플러그인·스킬·독립 CLI의 전송 정책이 다를 수 있습니다.
2. 상류 README·Privacy/Telemetry 문서·설정 도움말을 검토하고 기본값, 수집 항목, 외부 전송, 해제 방법을 구분합니다.
3. 업데이트 **확인**과 실제 자동 **설치**를 구분합니다. Claude Code 마켓플레이스 자동 갱신 여부도 확인합니다.
4. 문서가 없으면 `미확인`으로 두고 텔레메트리가 없다고 추측하지 않습니다. 필요한 경우 실행 코드를 살피고 네트워크를 독립적으로 검사합니다.
5. 정책을 변경할 때 이 표, 관련 도구 가이드, 두 README의 안내 및 CI를 함께 검증합니다.

## 기록상 한계

- 이 표는 특정 시점의 상류 문서 조사 결과입니다. 업데이트·설치 후 실제 실행 상태는 운영체제·버전·설정에 따라 달라집니다.
- 명시적인 `없음`과 **문서에서 찾지 못함**은 다릅니다.
- 완전한 프라이버시 또는 보안 감사를 의미하지 않습니다.
