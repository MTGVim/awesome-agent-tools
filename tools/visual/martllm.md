# MartLLM

<!-- catalog: {"name": "MartLLM", "upstream": "https://martllm.com", "types": ["mcp", "tool"], "agents": [], "category": "visual", "verification": "metadata", "install_mode": "manual-review", "last_reviewed": "2026-12-25"} -->

> 생성형 이미지·영상·음성·음악 모델을 한 키와 MCP로 호출하고, 호출 전에 상한 가격을 받는 호스팅 API

- **Upstream:** https://martllm.com · [MCP 문서](https://martllm.com/docs/mcp)
- **Types:** mcp, tool (호스팅 API · 원격 MCP)
- **Agents:** MCP 전송 호환 (Streamable HTTP + Bearer); Claude Code·Codex·Hermes 네이티브 플러그인 미확인 → `—`
- **Verification:** metadata (상류 문서와 키 없는 엔드포인트만 확인; 설치·실호출 미검증)
- **Install mode:** manual-review
- **Last reviewed:** 2026-12-25

## Why use it?

에이전트가 결과물에 쓸 실제 이미지·영상·음성·음악을 만들어야 할 때 씁니다. 다섯 종류를 각각 다른 벤더 계정으로 붙이지 않고 한 키와 한 MCP 주소로 처리합니다. 이 목록의 다른 항목과 다른 점은 가격 상한입니다. `POST /v1/quote`가 다음 호출의 `cost_usd`와 `max_cost_usd`를 먼저 돌려주고, 호출은 그 상한을 `max_cost`로 되돌려 보내며 서버가 초과 청구를 막습니다. 영상처럼 건당 단가가 큰 생성을 반복하는 루프에서 열린 지출을 막는 용도입니다.

주의: 이 저장소의 다른 도구처럼 코드나 저장소를 읽고 고치는 도구가 아니라 **자산 생산** 도구입니다. `시각화·콘텐츠`에 둔 이유이고, 코딩 보조로만 보면 다른 항목보다 느슨한 fit입니다.

## Requirements

HTTP를 호출할 수 있는 MCP 클라이언트와 API 키가 필요합니다. 키 없는 `tools/list`는 `get_model`, `list_models`, `quote` 세 개만 노출하므로 **생성에는 Bearer 키가 필수**입니다. Node.js나 로컬 런타임은 필요 없습니다. 지원 OS 제약은 미확인입니다(원격 호출만 하므로 사실상 없음).

## Install

공식 설치 명령이 아직 확정되지 않아 `manual-review`로 둡니다. MCP 클라이언트에 원격 서버를 등록하는 절차입니다.

1. [MCP 문서](https://martllm.com/docs/mcp)에서 해당 클라이언트용 설정 형식을 확인합니다.
2. 엔드포인트는 `https://api.martllm.com/mcp`이고 `Authorization: Bearer <키>` 헤더가 필요합니다.
3. 키는 대시보드에서 발급합니다. 첫 키 발급 시 무료 크레딧이 붙고 이후는 선불 크레딧입니다.

클라이언트별 정확한 설정 파일 경로와 명령은 상류 문서를 따르며, 이 가이드에서는 확인된 값만 적었습니다.

## Update

원격 서버이므로 로컬에 설치되는 것이 없습니다. 클라이언트 설정의 URL·헤더가 그대로면 갱신 작업이 없습니다. 도구 목록이 바뀌면 클라이언트에서 서버를 다시 조회합니다. 자체 버전 확인·자동 갱신 여부는 미확인입니다.

## Uninstall

클라이언트 설정에서 서버 항목을 지우면 됩니다. 이 저장소 쪽에서 추가한 파일은 `tools/visual/martllm.md` 하나입니다. 대시보드에 남는 크레딧·사용 기록은 별개이며, 남은 선불 크레딧의 처리 방침은 미확인입니다. 발급한 키는 대시보드에서 폐기합니다.

## Verify

`tools/list` 응답으로 등록·핸드셰이크를 확인할 수 있습니다. 키 없이 `POST https://api.martllm.com/mcp/public`에 `tools/list`를 보내면 세 도구가 돌아오고, 키를 넣은 `/mcp`는 63개를 돌려줍니다(2026-12-25 확인). **실제 생성 호출은 미검증**이며, 생성은 과금되므로 검증 시 `quote`로 상한을 먼저 확인하는 편이 안전합니다.

## Privacy & Updates

- **나가는 것:** 키가 붙은 요청은 `api.martllm.com`으로 가고, 프롬프트와 참조 이미지 등 입력이 벤더 모델로 전달됩니다. 키 없는 조회도 같은 호스트로 나갑니다.
- **기본/트리거:** MCP 도구 호출과 명시적 API 호출 시 발생합니다. 별도 텔레메트리 클라이언트는 미확인입니다.
- **수신자:** MartLLM 게이트웨이와, 그 뒤의 모델 판매자. 마켓플레이스 구조여서 요청이 어느 판매자에게 가는지는 모델·오퍼에 따릅니다.
- **해제:** 호출을 안 하면 전송되지 않습니다. 별도 opt-out 설정은 미확인입니다.
- **자동 업데이트·버전 확인:** 원격 서버라 로컬 갱신은 없습니다. 클라이언트의 자동 조회 동작은 클라이언트에 따릅니다.
- **출처:** [MCP 문서](https://martllm.com/docs/mcp) · [가격·과금 안내](https://martllm.com/llm-api-pricing) · 2026-12-25 정적 확인. 네트워크 패킷 검증과 전체 문서 감사는 미실시.

## Caveats

- 호스팅 전용이며 자체 호스팅 빌드가 없습니다. 소스 감사가 필요한 환경에는 맞지 않습니다.
- 선불 크레딧에 무료 티어가 없어 평가에도 비용이 듭니다.
- Gemini 네이티브 `generateContent` 형식은 없고 OpenAI·Anthropic 호환 형식만 제공합니다. Gemini 모델은 있지만 클라이언트가 OpenAI 형식을 지원해야 합니다.
- 가격 상한은 **호출 1건**을 제한할 뿐 총예산을 보장하지 않습니다. 루프 전체 상한은 호출 측에서 관리해야 합니다.
- 영상·음악은 비동기 작업이라 완료까지 기다리는 절차가 필요하며, 실패 호출은 과금되지 않는다고 상류가 밝히지만 실제 동작은 미검증입니다.
- 마켓플레이스 구조상 같은 모델도 오퍼에 따라 단가가 달라집니다. `quote`의 `cost_usd`는 실행 시점 오퍼 기준입니다.

## References

- [MCP 문서](https://martllm.com/docs/mcp)
- [가격·과금 안내](https://martllm.com/llm-api-pricing)
- [공개 디렉터리 등록용 llms.txt](https://martllm.com/llms.txt)
