---
title: "[AI 보안] PaperCut NG/MF 제로데이 — Anthropic Claude가 찾아낸 AI 생성 다단계 공격, 12월 29일 패치 예고"
seo_title: "PaperCut 제로데이 — Anthropic Claude가 찾은 AI 생성 공격"
slug: papercut-ng-mf-ai-generated-zero-day-anthropic-claude
date: "2026-12-25"
time: "09:00"
category: "AI 보안"
tags: ["PaperCut", "PaperCut NG/MF", "Zero-Day", "Anthropic", "Claude", "AI", "Exploit Chain", "CVD", "CVE-2026-81578", "CVE-2026-82078", "CISA KEV", "Mitigation"]
thumbnail: /assets/images/thumb_papercut_ai_zero_day.png
summary: "12월 24일 PaperCut이 NG/MF의 다음 보안 릴리스(26.0.8·25.0.15)를 12월 29일 오전 8시(KST)로 예고했다. 보안 권고가 아니라 사전 공지다. 보안 인텔리전스 그룹과 Anthropic 보안 연구소의 기밀 브리핑에 따르면 'AI가 생성한 다단계 공격'이 이미 인터넷에서 도달 가능한 서버를 겨냥해 개발·사용 중이다. Anthropic 연구원들은 자체 탐지로 이상 활동을 포착한 뒤 Claude로 잠재적 익스플로잇을 식별해 실험실에서 재현했고, CVD 정책으로 PaperCut에 전달했다. CVE 번호와 기술 상세는 릴리스 당일 공개된다. 그때까지 할 수 있는 일은 인터넷 인바운드 차단과 IoC 점검, 그리고 8월 CVE-2026-81578·82078 사슬과 12월 10일 게시판이 드러낸 PaperCut의 약점 유형을 기준으로 한 노출 정리다."
author: "김도현"
cover: /assets/images/thumb_papercut_ai_zero_day.png
---

## 패치 날짜가 CVE보다 먼저 왔다

12월 24일 오후 2시(KST, 호주 동부 서머타임 16시), PaperCut이 자사 기술지원 KB에 「사전 공지 — 2026년 12월 29일 화요일에 예정된 PaperCut NG/MF 보안 업데이트」를 올렸다. 순서가 보통의 보안 권고와 반대다. 버전과 날짜가 먼저 나왔고, CVE 번호와 기술 상세는 아직 없다. 공지는 12월 29일 오전 10시 AEDT(12월 28일 23:00 UTC, 한국시간 **12월 29일 오전 8시**)에 **PaperCut NG/MF 26.0.8과 25.0.15**를 배포한다고 예고한다.

이유는 공지의 첫 문단에 있다. PaperCut은 보안 인텔리전스 그룹들과 **Anthropic 보안 연구소(Anthropic's security research lab)**로부터 기밀 브리핑을 받았고, 그 내용은 "복잡한 AI 생성 다단계 공격(complex AI generated multi-step attacks)이 현재 PaperCut NG/MF를 대상으로 개발되고 사용되고 있으며, 인터넷에서 도달할 수 있는 서버들에 대한 표적 악용을 인지하고 있다"는 것이다. "Anthropic 보안 연구소와 외부 보안 전문가들이 찾은 복잡한 익스플로잇 사슬에 대한 수정을 개발했다"고 적었다.

Anthropic이 이 사건에 들어온 경로는 FAQ에 한 문단으로 나온다. Anthropic 보안 연구원들이 **자체 탐지 체계**로 문제가 되는 활동을 인지해 조사에 들어갔고, **Claude의 도움으로** 잠재적 익스플로잇을 식별해 자사 실험실 환경에서 재현했다는 것이다. 이를 조정된 취약점 공개(CVD) 정책에 따라 PaperCut에 전달해 대응을 앞당겼다고 한다. PaperCut은 다른 외부 보안 연구자들의 도움도 받았다고 덧붙였다.

PaperCut은 "지난 몇 달 사이 PaperCut을 겨냥한 두 번째 주요 AI 지원 공격임을 알고 있다"고 썼다. 첫 번째가 8월의 CVE-2026-81578·CVE-2026-82078 사슬이다. 다만 두 캠페인의 공격자가 같은지에 대해 PaperCut은 "공격자의 신원에 대해 아는 바가 없고 브리핑을 받지도 않았다"고 선을 그었다. 브리핑이 다룬 것은 공격자보다 **PaperCut을 쓰는 조직의 유형과 방대한 설치 기반**이었다고 한다. 내부와 외부 네트워크 경계에 놓이는 제품 — 경계 게이트웨이, 네트워크 보안 장비, PaperCut NG/MF 같은 자체 구축 제품 — 이 표적이 되고 있다는 설명이다.

이번 공격의 주체, 피해 서버 수, 침해 시점, CVE 번호는 모두 비공개다. 공개된 것은 "공격 사슬은 정교하고 복잡하며 여러 CVE를 연쇄한다(a sophisticated and complex chain, chaining multiple CVEs)"는 설명, 릴리스와 함께 보안 권고에서 CVE를 발표하겠다는 약속, 그리고 내부 보안 강화와 경계·인접 경로 검토에서 추가로 식별한 CVE도 함께 공개하겠다는 예고다. PaperCut은 "지금 공유할 수 있는 것은 이 페이지의 전부"라며 "지원팀, 리셀러, 계정 담당자도 공격에 대해 더 아는 내용이 없다"고 못 박았다.

| 시각 (KST) | 사건 |
| :--- | :--- |
| 2026-08-27 08:42 | 교육 기관 고객의 PaperCut MF 서버 침해 신고(호주 동부 09:42). PaperCut P0 선언, 긴급 패치 세 차례 |
| 2026-08-31 | CISA KEV에 CVE-2026-81578·CVE-2026-82078 등재 |
| 2026-09-10 | 유지보수 릴리스 26.0.5·25.0.13·24.1.10 |
| 2026-11-23 | 26.0.7 릴리스(12월 10일 게시판의 CVE-2026-94182 등 8건 포함) |
| 2026-12-08 | 25.0.14 릴리스 |
| 2026-12-24 14:00 | PaperCut, 12월 29일 보안 릴리스 사전 공지 게시 |
| 2026-12-24 22:02 | BleepingComputer 보도 |
| 2026-12-25 01:02 | The Hacker News 보도 |
| 2026-12-29 08:00 | 26.0.8·25.0.15 배포 예정. 보안 권고와 CVE 상세 공개 |

PaperCut이 공지에서 강조하는 시간 감각은 두 가지다. 하나는 **연말 저인력 기간을 노린 시점**이라는 점이다. "이 공격이 저인력을 이용하려고 연중 이 시기에 맞춰졌을 가능성이 크다"고 적는다. 다른 하나는 **패치 공개 뒤의 속도**다. "업계는 24~48시간 안에 자동화 봇이 수정을 리버스 엔지니어링해 무기화한다는 것을 확인하고 있다"며, 12월 10일 게시판 이후 이미 올렸더라도 12월 29일 릴리스가 나오면 바로 적용할 수 있게 정비 창을 잡아 두라고 요청한다.

## 사슬은 아직 비공개다 — 다만 PaperCut의 앞선 두 사건이 모양을 보여 준다

12월 25일 오전 9시 현재, 이번 사슬의 구성 요소를 직접 지목할 1차 자료는 없다. CVE 번호도, 영향 버전 범위도, 파일 이름도 공개되지 않았다. 그래서 이 글은 없는 함수명이나 라인 번호를 만들지 않는다. 대신 PaperCut NG/MF의 구조와 최근 몇 달 사이 공개된 두 건의 1차 권고를 통해 **어느 표면에서 어떤 종류의 결함이 이 사슬에 재료로 쓰일 수 있는지**를 정리한다. 아래의 8월·12월 결함은 이번 사슬의 구성 요소로 확인된 것이 아니며, 이번 사슬이 같은 컴포넌트를 건드리는지도 PaperCut은 밝히지 않았다.

PaperCut NG와 MF는 조직이 자기 서버에 설치하는 **자바 기반 웹 애플리케이션**이다. GreyNoise는 자체 보고서에서 "자체 구축형 자바 웹 애플리케이션이며 윈도우에서는 기본적으로 SYSTEM 수준 권한으로 돌고, 보통 도메인에 가입돼 Active Directory와 통합된다"고 설명한다. 기본 포트는 HTTP **9191**, HTTPS **9192**(SSL), 임베디드 복합기용 기기 RPC **9193**, Print Provider와 통신할 때 쓰는 HTTPS **9195**다. 관리자 화면은 `http://<서버>:9191/admin`, 사용자 화면은 `/user`, 중앙 보고서는 `/central-reports`, Web Cashier는 `/webcashier`, 배포(Release) 기능은 `/release`로 들어간다. 관리자 화면의 `About > Version info`에서 애플리케이션 서버 버전을 본다.

| CVE | 결함 유형 (CWE) | PaperCut 권고의 요지 |
| :--- | :--- | :--- |
| CVE-2026-81578 | 인증 우회 (CWE-306) | 관리 기능을 겨냥한 무인증 원격 요청이 접근 검증을 마치기 전에 백엔드 동작을 실행한다. 일부 시스템 설정 변경이 가능하다. CVSS 4.0 8.8 |
| CVE-2026-82078 | 안전하지 않은 동적 클래스 로딩 (CWE-470) | DB 연결 유틸리티가 설정된 드라이버 이름으로 클래스를 인스턴스화하면서 허용 목록 검증이 없다. 설정이 조작되면 클래스패스의 임의 자바 바이트코드가 PaperCut 서버 권한으로 실행된다. CVSS 4.0 9.4 |
| CVE-2026-94182 | 부적절한 인가 (CWE-1390) | Application Server에 네트워크로 접근할 수 있는 무인증 공격자가 Release Station XML-RPC용 유효 토큰을 얻는다. 사용자 열람, 카드 PIN 재설정, 내부 사용자 생성, 인쇄 작업 제어, 연결된 디렉터리 자격증명 추측이 가능하다. CVSS 4.0 9.3 |
| CVE-2026-85099 | 인증 우회·스푸핑 (CWE-290·306) | Site Server와 Application Server 양쪽에 접근할 수 있는 무인증 공격자가 내부 서버 식별자를 얻어 Site Server를 사칭한다. DB 동기화 데이터에 접근하게 된다. CVSS 4.0 9.2 |
| CVE-2026-101119 | 외부 클래스 로더 (CWE-470) | 관리자 권한과 별도의 파일 시스템 쓰기 권한을 이미 가진 공격자가 클래스패스에 악성 자바 클래스를 놓으면 코드가 실행된다. CVSS 4.0 7.5 |

8월 사슬의 구조는 Rapid7 분석에 비교적 자세히 나와 있다. PaperCut은 자바 웹 프레임워크 **Apache Tapestry**를 쓴다. Tapestry의 "complex direct" 요청 형식은 **화면에 표시할 페이지**와 **컴포넌트를 실행할 페이지**를 따로 지정할 수 있는데, PaperCut은 표시되는 페이지에 대해서만 접근 검증을 했다. 공개된 Error 페이지나 Exception 페이지를 표시용으로 고르면, 관리자 컴포넌트(`ConfigEditor`, `UserList`)를 무인증으로 호출할 수 있었다.

Rapid7이 기록한 요청 경로는 이렇게 생겼다(경로의 `1`은 임의의 값이 될 수 있고 `Error` 자리는 `Exception`이나 `Home`도 가능했다고 한다).

```text
/app?service=direct/1/Error/ConfigEditor/quickFindForm
/app?service=direct/1/Error/ConfigEditor/$Form
/app?service=direct/1/Error/UserList/$QuickFind.$Form
```

앞의 두 요청으로 설정 편집기에 들어가 외부 사용자 조회 설정 네 개(`user-lookup.db-driver`, `user-lookup.db-url`, `user-lookup.id-to-username-sql`, `user-lookup.enabled`)를 바꿨다. 원래 관리자가 사내 카드 DB에 붙으려고 쓰는 기능이다. 공격자는 여기에 악의적인 JDBC 연결과 SQL 문을 넣었다. PaperCut에 번들된 Apache Derby 드라이버로 `CALL` 문을 보내 Derby의 `foreignViews` 기능을 깨우면, Derby가 공격자가 지정한 H2 JDBC URL을 열고, H2가 인라인 `INIT` 문으로 JavaScript 기반 트리거를 만든다. PaperCut에 포함된 Nashorn 자바스크립트 엔진이 그 트리거에서 운영체제 프로세스를 띄운다. 마지막으로 세 번째 요청으로 사용자 검색을 실행하면 외부 조회가 발동하며 악성 SQL이 돌았다. PaperCut의 CEO는 9월 1일 글에서 이 사슬을 "핵심 제품의 인증 우회에 이어 원격 코드 실행까지 가는 복잡한 다단계 사슬"이며 "거의 쓰이지 않는 외부 DB 카드 번호 조회 기능"을 이용한 것이라고 설명했다.

12월 10일 게시판이 보여 준 것은 다른 각도의 결함이다. CVE-2026-94182는 **Release Station XML-RPC 인터페이스의 토큰이 인증 없이 발급될 수 있는** 문제였고, PaperCut은 "Release Station을 쓰지 않아도 영향받는다"고 적었다. CVE-2026-85099는 Site Server–Application Server 사이의 서버 간 신뢰 확인 문제였다. CVE-2026-101119는 8월의 CVE-2026-82078과 같은 CWE-470(외부 입력으로 클래스·코드 선택) 계열이다. 세 건 모두 공격자가 손에 넣어야 하는 사전 조건이 서로 다르지만, 공통된 모양은 있다. **하나의 HTTP 요청 안에서 검증되는 부분과 실제로 동작하는 부분이 어긋나고, 설정값이 클래스 이름이나 승인 토큰처럼 실행 경로를 고르는 데 쓰인다.** 이번 사슬이 "여러 CVE를 연쇄"한다는 공지 문장은 이 모양과 같은 계열의 결함을 이어 붙였을 가능성을 시사하지만, 어느 결함인지는 12월 29일 권고가 나와야 확정된다.

이번 KB의 IoC 목록도 단서를 준다. 종전 8월 권고에는 없던 **`[install dir]/server/lib-ext/`의 모르는 플러그인 파일**과 **Application Server에서 낯선 외부 주소로 나가는 아웃바운드 연결**이 새로 들어왔다. `server/lib-ext`는 PaperCut이 확장 모듈(결제 게이트웨이 모듈 등)을 두는 디렉터리다. 서버 쪽 자바 클래스나 플러그인이 떨어지는 자리이고, 아웃바운드는 획득한 서버에서 다음 단계로 나가는 연결을 뜻한다. 8월 사슬이 최종적으로 `server/lib/`에 클래스를 떨어뜨려 코드를 실행했던 것과 같은 방향의 흔적이지만, 이것은 목록에서 읽어 낸 추정이지 확인된 내용은 아니다.

## 익스플로잇은 아직 설명되지 않았다 — 지금 돌릴 수 있는 탐지

공지가 말하는 공격의 실제 모습은 세 문장이 전부다. AI가 생성한 다단계 공격이 개발·사용 중이다. 인터넷에서 도달 가능한 서버에 표적 악용이 있다. 연말 저인력을 노렸을 가능성이 크다. 어떤 요청을 어떤 순서로 보내는지, 어떤 파일이 남는지는 아직 공개되지 않았다. 그래서 지금 할 수 있는 탐지는 PaperCut이 직접 공개한 IoC 목록과 제품 구조를 기준으로 삼는다. 아래 항목은 모두 12월 24일 공지의 IoC 목록을 PaperCut 문서로 확인한 경로·설정에 대응시킨 것이다.

**첫째, 밖에서 서버에 닿을 수 있는지부터 확정한다.** PaperCut은 "방화벽 규칙, 포트 포워딩, 역프록시, 로드밸런서, 게시된 서비스를 네트워크·IT 팀과 함께 확인하라"고 적는다. 8월에도 "많은 고객이 포트가 실수로 노출돼 있었다는 사실을 발견했다"고 공지가 밝혔다. 서버가 스스로 아는 청취 포트는 이렇게 확인할 수 있다.

```bash
# 리눅스: PaperCut Application Server 청취/연결 상태
ss -tlnp | grep -E ':(9191|9192|9193|9195)\b'
ss -tnp state established | grep -E ':(9191|9192)\b'

# 윈도우 PowerShell
Get-Process pc-app | ForEach-Object { Get-NetTCPConnection -OwningProcess $_.Id | Sort-Object State }
```

PaperCut의 방화벽 문서는 중요한 불변식을 하나 적어 둔다. "모든 연결은 클라이언트와 보조 서버에서 기본 서버로 들어오는 **인바운드**다. 기본 서버가 워크스테이션이나 보조 서버로 나가는 아웃바운드 연결은 없다." 24.0 이상은 예외가 하나 있다. Global Entitlements Service(`https://mf.cloud.papercut.com/*`)로 가는 443 아웃바운드다. 그 밖의 아웃바운드가 Application Server 프로세스에서 보인다면 공지 IoC의 "낯선 외부 주소로의 아웃바운드"에 해당한다.

**둘째, 설정과 계정 명부를 본다.** 공지가 나열한 인적·설정 흔적은 이렇다. 모르는 관리자나 사용자 계정, 관리자 권한의 예기치 않은 변경, 계정이 만들어졌다가 삭제된 흔적, 팀이 하지 않은 Scan actions·Site Server·설정 변경이다. 관리자 화면(`http://<서버>:9191/admin`)의 권한 화면과 `Options > Actions > Config editor`, 그리고 기본 제공 `admin` 계정의 최근 변경 시각을 기준으로 비교하면 된다. 8월 사건에서는 `ConfigEditor`와 `UserList`가 직접 공격 표면이었다.

**셋째, 파일과 로그를 본다.** 공지의 항목은 `[install dir]/server/lib-ext/`에 설치한 적 없는 플러그인 파일, 그리고 `server.log`가 없어졌거나 잘렸거나 수정된 경우다. 로그는 Application Server 기준 `[app-path]/server/logs/server.log`(예: `C:\Program Files\PaperCut MF\server\logs\server.log`, 로테이션 파일은 `server.log.*`)에 남고, 관리자 화면의 `Logs > Application Log`에서도 볼 수 있다. 서비스 재시작은 같은 폴더의 `service.log`(윈도·리눅스, macOS는 `server-out.log`)에 찍힌다. 설명 없는 재시작은 이 파일의 시각과 빈도로 확인한다.

```bash
# 확장 디렉터리 목록과 최근 변경 파일 (경로는 설치본에 맞게)
ls -la "/opt/PaperCut MF/server/lib-ext/" 2>/dev/null || ls -la "/Applications/PaperCut MF/server/lib-ext/"
find "/opt/PaperCut MF/server" -newermt '2026-12-01' -type f -printf '%TY-%Tm-%Td %TH:%TM %p\n' 2>/dev/null | sort
ls -l "/opt/PaperCut MF/server/logs/server.log"*
```

참고로 8월 사건에서 PaperCut이 1차로 공개한 흔적은 이런 모양이었다. `server.log`의 `ERROR No suitable driver found for jdbc:no:x`, `DB URL: jdbc:derby:memory:pwn;create=true`, `Database error looking up cardID: VALUES CAST(X'cafebabe`, `DB URL: jdbc:no:x DB Driver: <5글자 랜덤>` 같은 문자열, 설치 디렉터리 아래 `server\lib\<5글자>.class`, `server\data\content\<5글자>.cmd`, `.out` 파일, 그리고 `pc-app.exe`가 `cmd.exe` 자식을 띄워 `whoami & ver`를 실행하는 행위였다. 뒤이어 `C:\ProgramData\JWrapper-Remote Access\...` 경로의 `SimpleService.exe`를 "Remote Access Service"라는 이름의 서비스로 설치한 SimpleHelp 에이전트와 AnyDesk 설치가 관측됐다. 이번 사슬이 같은 산출물을 남긴다는 보장은 없고, 오히려 PaperCut은 이번에 **`server/lib-ext/` 플러그인**과 **아웃바운드**를 앞세웠다. 두 세트를 함께 검색어로 두는 편이 낫다. 8월 권고는 "위 지표가 없다고 해서 침해되지 않았다는 확인은 아니다"라고 못 박았다.

**넷째, 보안 장비의 경보를 본다.** 공지 목록의 마지막은 "PaperCut Application Server와 관련된 엔드포인트 보호나 네트워크 모니터링 도구(WAF, SIEM, IDS/IPS)의 경보"다. PaperCut은 "EDR, SIEM, IDS/IPS가 실제로 모니터링되고 최신 상태인지 확인하라"고 요청한다. GreyNoise는 8월 캠페인에서 Cloudflare WAF가 한 대상을 막아낸 사례를 기록했다. 경계 장비가 살아 있는지가 AI 속도의 공격에서도 차이를 만든다.

## 패치 전 할 수 있는 것, 12월 29일에 할 것

12월 29일 08:00(KST)까지 패치는 없다. 조기 배포나 개별 패치를 달라는 질문에 PaperCut은 "아니요. 모든 고객에게 예외 없이 같은 시점에 배포한다. 일부 고객에게 먼저 주면 나머지 모두를 위험에 빠뜨리게 된다"고 답했다. 관리자가 지금 할 수 있는 일은 노출을 줄이고 준비를 끝내는 것이다.

| 지금 할 일 | 대상 | 비고 |
| :--- | :--- | :--- |
| 인터넷 인바운드 차단 | Application Server | 방화벽에서 인터넷발 인바운드를 전면 차단. 역프록시를 통한 접근도 포함 |
| 원격 관리 경로 정리 | 관리자 접속 | VPN 뒤로 옮긴다. 주소를 숨기거나 포트를 바꾸는 것만으로는 보호되지 않는다 |
| 침해 흔적 점검 | 서버·로그·계정 | 위 IoC 목록. 침해 의심 시 현재 백업 보관 → Application Server 완전 와이프·재구축 → 의심 행위 이전의 깨끗한 백업 복원 |
| 정비 창 확보 | 12월 29일 08:00 KST | 26.0.7·25.0.14 사용자도 다시 올려야 함. v24 이하는 v26 선행 업그레이드 |

PaperCut은 "역프록시만으로는 보호되지 않는다. 인터넷에서 나를 통해 PaperCut에 닿을 수 있다면 서버를 공개된 것으로 취급하고 그 접근을 막아라"고 선을 긋는다. "모든 기능을 쓰지 않으니 괜찮다"는 것도 통하지 않는다고 명시한다. 결제 게이트웨이처럼 서버가 인터넷에 있어야 하는 기능을 쓴다면 "불편한 것은 알지만 패치가 나올 때까지 서버를 인터넷에서 내리는 것을 여전히 권한다"고 적는다. 팀이 연말 휴가에 들어간다면 "휴가 가기 전에 인터넷 접근을 막고, 업그레이드할 수 있을 때까지 막아 둬라"고 한다.

버전 기준은 이렇다. 이번 릴리스 대상은 **26.0.8과 25.0.15**다. 12월 10일 게시판의 CVE-2026-94182 등을 고친 **26.0.7과 25.0.14도 이번 릴리스에 들어가는 내용을 전부 담고 있지 않기 때문에** 다시 올려야 한다고 PaperCut이 명시했다. **24 이하 버전으로의 백포트는 "기술적으로 가능하지 않다(not technically feasible)"**고 했다. 24 이하를 쓰는 조직은 12월 29일 전에 26으로 올려 두고, 26.0.8이 나오면 바로 적용하는 순서다. PaperCut Hive, PaperCut Pocket, Mobility Print, Print Deploy는 이번 취약점의 영향을 받지 않는다.

12월 29일 릴리스가 나오면 공지대로 제품 내 "Check for upgrades" 기능으로 26.0.8 또는 25.0.15를 받고, 같은 날 공개될 보안 권고에서 CVE 번호와 영향 범위를 확인한다. 8월 사건에서는 유지보수 릴리스가 나오면서 "Site Server와 보조 서버도 패치 버전으로 올려야 한다"고 했다. 이번 공지에는 컴포넌트별 지침이 아직 없지만, Application Server 외에 Site Server가 있다면 같은 패치 주기에 넣는 것이 8월 전례와 맞다. 패치 후에는 공지의 경고대로 **24~48시간 안에 자동화 봇이 수정을 뜯어 무기화**할 수 있으니, 유지보수 창을 12월 29일 오전에 맞춰 두는 편이 안전하다.

이미 침해가 의심된다면 순서가 다르다. PaperCut은 **현재 백업을 보관하고, Application Server를 완전히 와이프해 재구축한 뒤, 의심 행위가 탐지되기 이전에 받아 둔 깨끗한 백업으로 복원하라**고 권한다. 조직의 보안 사고 대응 절차를 가동하고 표준 사고 대응 절차를 따르라는 것도 함께 적는다. "개별 환경에 대한 우리의 식견은 제한적이라 침해 서버의 영향 범위를 확인하거나 평가할 수 없다"고 선을 그으므로, 범위 산정은 조직 내부의 포렌식과 자격증명 회전(PaperCut 관리자 계정, AD 통합 계정, 외부 카드 DB 자격증명)으로 직접 해야 한다.

PaperCut은 8월 사건 이후 CEO 글에서 이렇게 적었다. "2023년 사건의 가장 큰 교훈은 첫 공격자가 문제의 가장 큰 부분이 아닐 수 있다는 것이다. n-day 취약점에 대한 정보가 공개되자 추가 공격 그룹이 움직였다." 이번에 패치 예정일을 닷새 전에 알린 것도 같은 계산이다. 릴리스를 고의로 지연하느냐는 질문에 PaperCut은 "아니요. 준비와 조율을 위해 사전 공지하는 것이며, 그동안 연구와 강화를 계속한다"고 답했다. 8월과 달리 이번에는 **공격보다 공지가 먼저** 왔다는 점이 차이다. 나머지 계산은 각 조직의 12월 29일 오전에 달려 있다.

## 확인되지 않은 것들

- 이번 사슬의 CVE 번호, 영향 버전 범위, 기술 상세, 익스플로잇 요청·파일 이름은 공개되지 않았다. 12월 29일 보안 권고에서 발표된다고 PaperCut이 예고했다.
- 공격자 신원, 피해 서버 수, 침해 시점은 미공개다. 8월 캠페인과 같은 공격자인지에 대해서도 PaperCut은 "신원에 대해 아는 바가 없다"고 했다.
- 이번 사슬이 8월의 CVE-2026-81578·CVE-2026-82078이나 12월 10일 게시판의 CVE들과 같은 컴포넌트를 건드리는지 확인되지 않았다. 이 글의 구조 분석은 공개된 1차 권고와 제품 문서에서 나온 것이며 이번 사슬의 원인으로 확정한 것이 아니다.
- Anthropic이 "제로데이를 찾았다"는 표현은 공지 문장을 요약한 것이다. PaperCut의 원문은 Anthropic 연구원들이 자체 탐지로 이상 활동을 인지한 뒤 Claude의 도움으로 잠재적 익스플로잇을 식별하고 실험실에서 재현했다는 순서다.
- 12월 25일 09:00 KST 기준 CISA KEV 카탈로그는 `2026.12.23`판(1,867건) 그대로이며, 이번 건은 CVE가 없어 KEV에 오를 수 없다. 8월 두 CVE는 KEV에 2026-08-31 등재됐다.
- 이 글은 익스플로잇을 실행하거나 재현하지 않았다. 공개된 1차 공지와 8월 권고·분석만으로 정리했다.
- 12월 29일 패치의 diff는 당연히 아직 없다. 공지는 26.0.8·25.0.15 두 버전과 24 이하 백포트 불가만 밝혔고, 그 밖의 브랜치별 일정은 적지 않았다.

*참고 자료: [PaperCut KB — Advance notice: PaperCut NG/MF security update scheduled for Tuesday, 29 December 2026](https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/) · [PaperCut KB — PaperCut NG/MF Security Bulletin (10 Dec 2026)](https://www.papercut.com/kb/Main/security-bulletin-dec-2026/) · [PaperCut KB — URGENT Security Advisory: PaperCut NG/MF Security Bulletin (27 Aug 2026)](https://www.papercut.com/kb/Main/security-bulletin-27-aug-2026-urgent-security-advisory/) · [PaperCut KB — Firewall Ports used by NG & MF](https://www.papercut.com/kb/Main/FirewallPorts/) · [PaperCut KB — Important Log Files to Check](https://www.papercut.com/kb/Main/ImportantLogsToCheck/) · [PaperCut KB — How to check PaperCut NG/MF component version numbers](https://www.papercut.com/kb/Main/how-to-check-version-numbers/) · [PaperCut Blog — Behind the scenes: What happened after 9:42 a.m. on the 27th August 2026](https://www.papercut.com/blog/news/behind-the-scenes-august-security-incident/) · [The Hacker News — PaperCut Warns of Active Exploitation of Multiple Unpatched Flaws in Internet-Facing NG/MF Servers](https://thehackernews.com/2026/12/papercut-warns-of-ai-generated-attacks.html) · [BleepingComputer — PaperCut NG, MF servers targeted in AI-assisted zero-day attacks](https://www.bleepingcomputer.com/news/security/papercut-ng-mf-servers-targeted-in-ai-assisted-zero-day-attacks/) · [GreyNoise — Agents Gone Wild: An AI-Orchestrated Global Campaign Against PaperCut NG/MF](https://www.greynoise.io/blog/ai-orchestrated-campaign-against-papercut-ng-mf) · [Rapid7 — PaperCut NG/MF Critical Zero-Day Exploited in the Wild](https://www.rapid7.com/blog/post/etr-papercut-ng-mf-critical-zero-day-exploited-in-the-wild/) · [The Hacker News — PaperCut Attacker Uses Hundreds of AI Agents to Compromise 440+ Instances](https://thehackernews.com/2026/09/papercut-attacker-uses-hundreds-of-ai.html) · [CISA KEV Catalog 2026.12.23](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json)*
