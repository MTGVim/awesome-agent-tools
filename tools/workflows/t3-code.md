# T3 Code

<!-- catalog: {"name":"T3 Code","upstream":"https://github.com/pingdotgg/t3code","types":["tool"],"agents":["Claude Code","Codex"],"category":"workflows","verification":"personal","install_mode":"agent-guide","last_reviewed":"2026-12-08"} -->

코딩 에이전트를 내 머신에서 실행하고 데스크톱·웹·모바일에서 같은 작업 스레드를 이어가는 앱입니다.

- **Upstream:** https://github.com/pingdotgg/t3code
- **Types:** tool
- **Agents:** Claude Code, Codex
- **Verification:** personal
- **Install mode:** agent-guide
- **Last reviewed:** 2026-12-08

## Why use it?

원격에서 만든 웹페이지를 휴대폰에서 열고 스크롤과 터치를 직접 확인할 수 있습니다. 에이전트가 토큰 같은 시크릿을 요청하면 전용 입력창이 뜹니다. MP4는 앱 안에서 HTTP로 스트리밍해 재생합니다. 큐레이터는 원격 웹 테스트가 잦아 이 흐름을 써 보고 [Orca](../../archive/orca.md)에서 옮겼습니다.

## Requirements

데스크톱은 macOS·Windows·Linux를 지원합니다. 서버에서 사용할 에이전트를 설치하고 로그인해야 합니다. 휴대폰 등 다른 기기에서 접속하려면 서버와 연결 경로를 설정하고 기기를 페어링합니다. Intel Mac에는 독립 `t3` 바이너리가 제공되지 않으며 데스크톱 앱을 사용할 수 있습니다.

## Install

[공식 설치 가이드](https://github.com/pingdotgg/t3code/blob/main/docs/user/install.md)에서 플랫폼에 맞는 데스크톱 또는 CLI 배포판을 선택합니다. 상시 접속할 서버는 `t3 up`에서 백그라운드 서비스와 접속 방식을 설정합니다. [원격 접속 가이드](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md)

## Update

데스크톱 사이드바의 **Update**에서 앱과 연결 환경의 업데이트를 확인합니다. 서버만 업데이트하려면 **Settings → Environments → Update server**를 사용합니다. 독립 CLI는 호스트에서 `t3 update`를 실행하며, Nix·AUR 설치는 해당 패키지 관리자로 갱신합니다. [업데이트 가이드](https://github.com/pingdotgg/t3code/blob/main/docs/user/updating.md)

## Uninstall

독립 CLI는 `t3 uninstall`로 서비스, 실행기, 내려받은 버전을 제거합니다. 스레드와 프로젝트 데이터가 있는 `~/.t3/userdata` 및 `service.env`는 보존됩니다. 데스크톱 앱은 설치에 사용한 운영체제나 패키지 관리자의 제거 절차를 따릅니다. [백그라운드 서비스 가이드](https://github.com/pingdotgg/t3code/blob/main/docs/user/background-service.md)

## Verify

큐레이터는 데스크톱과 Linux 서버를 사용했고, 폰에서 원격 페이지를 조작하고 앱에서 MP4를 재생했습니다. 새 환경에서는 작업 스레드 하나를 연 뒤 연결한 기기에서 같은 스레드와 미리보기가 열리는지 확인합니다. 다른 운영체제의 설치와 동작은 미확인입니다.

## Caveats

원격 브라우저 탭 스트리밍과 미리보기 터널은 서로 다른 기능입니다. 미리보기 터널을 끄면 **Open on this device**와 포트 전달이 비활성화되며, 호스트에서 스트리밍하는 탭은 계속 열 수 있습니다. 클라이언트와 서버 버전 차이로 연결이 제한될 수 있습니다. [원격 접속 가이드](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md)

## Privacy & Updates

서버는 기본적으로 모델, 요청 결과, 소요 시간, 토큰 수 등 사용 이벤트를 `ingest.t3.codes`로 보냅니다. T3 Connect의 연결 진단은 Axiom으로 전송됩니다. 서버 시작 전에 `T3CODE_TELEMETRY_ENABLED=false` 또는 `DO_NOT_TRACK=1`을 설정하면 사용 이벤트와 릴레이 추적이 꺼집니다. 모바일 앱은 **Settings → About T3 Code → Diagnostics**에서 충돌 보고와 연결 진단을 각각 끌 수 있습니다. 서버의 버전 확인은 각 머신의 레지스트리 설정을 따르며, 앱·서버 업데이트 절차와 모바일 백그라운드 업데이트는 별도로 관리됩니다. 2026-12-08 공식 문서 기준입니다. [텔레메트리](https://github.com/pingdotgg/t3code/blob/main/docs/user/telemetry.md) · [업데이트](https://github.com/pingdotgg/t3code/blob/main/docs/user/updating.md)

## References

- [Upstream](https://github.com/pingdotgg/t3code)
- [MP4 스트리밍 변경](https://github.com/pingdotgg/t3code/pull/9023)
- [원격 미리보기 터널 변경](https://github.com/pingdotgg/t3code/pull/37947)
