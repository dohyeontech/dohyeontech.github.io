---
title: "[침해 분석] 테마 헤더 하나로 SSO를 넘겼다 — LLM 에이전트가 닷새에 세 곳을 뚫은 방법"
seo_title: "테마 헤더 하나로 SSO를 넘겼다 — Apereo CAS 무인증 RCE"
slug: apereo-cas-theme-spel-llm-agent-intrusions
date: "2026-12-08"
time: "09:38"
category: "침해 분석"
tags: ["Apereo CAS", "SpEL 주입", "무인증 RCE", "theme 헤더", "Thymeleaf", "LLM 에이전트", "SSO", "CVE 없음", "CISA KEV"]
thumbnail: /assets/images/thumb_apereo_cas_theme_spel.png
summary: "10월 4일부터 9일까지 닷새 동안 Apereo CAS를 쓰는 세 조직이 뚫렸고, 침입자 명령은 모두 Java CAS 프로세스의 자식으로 떴다. Apereo가 9월 8일 내놓은 공지는 theme 헤더 하나로 로그인 화면에서 인증 없는 원격 코드 실행이 된다고 적었는데, 이 결함에는 CVE 번호도 CVSS 점수도 없고 CISA KEV에도 오르지 않았다. CAS가 테마 이름을 정의 목록과 대조하지 않고 뷰 이름으로 넘기던 코드 경로, 9월 9일 붙은 검증 패치와 그 테스트가 막은 것, 7.3.8.3 태그에서 실제로 확인된 변경, 그리고 TOTP 시드 9,000개가 새어 나간 뒤에 남는 일을 1차 자료로 정리한다."
author: "김도현"
---

12월 7일 CrowdStrike의 적대자 추적팀(Counter Adversary Operations)이 보고서를 냈다. 10월 4일부터 9일까지, 닷새 동안 세 조직의 Apereo CAS 서버가 뚫렸다. 미국의 물류 회사, 다국적 보험사, 미국의 보험사다. 세 건 모두 침입자의 명령이 자식 프로세스로 뜬 부모가 Java로 돌아가는 CAS 프로세스였다는 점이 같고, 침입자가 쓴 도구·C2 포트·셸·유출 방식은 거의 전부 달랐다.

세 건을 하나로 묶은 것은 침입 흔적이 아니라 흐름이다. 첫 번째 침입의 흔적을 읽고 다음 단계를 정했고, 두 번째에서 도구를 디버깅했고, 세 번째에서는 74분짜리 세션 하나로 세 대의 CAS 노드를 오가며 자체 암호화 클래스를 역공학했다. 활동 사이의 정지 구간은 8분에서 21분이었고, 그 뒤에는 목표 자체가 바뀌었다. CrowdStrike가 본 것은 손으로 두드린 플레이북이 아니라 지시를 받은 에이전트였다.

이 캠페인이 지금 다시 볼 이유는 공격 기법이 아니라 입구 쪽에 있다. Apereo가 9월 8일 낸 CAS 취약점 공지는 이렇게 시작한다. "인증되지 않은 공격자가 공개 로그인 엔드포인트에 조작된 `theme` 헤더를 보내 CAS 서버에서 임의 명령을 실행할 수 있다. 자격증명, 시크릿, 사용자 상호작용, 선택적 CAS 모듈, 쓰기 가능한 파일, 아웃바운드 연결이 전부 필요 없다." 공격면이 로그인 화면의 HTTP 헤더 한 줄이라는 뜻이다.

| 항목 | 확인된 값 | 근거 |
| :--- | :--- | :--- |
| 영향 제품 | Apereo CAS 서버 7.3.x (프로젝트 공지) | Apereo 공지 2026-09-08 |
| 취약 유형 | 테마 이름을 통한 SpEL 주입 → 무인증 RCE, CAS 서비스 계정 권한 | Apereo 공지, CrowdStrike 보고서 |
| CVE | **없음** — 12월 8일 NVD 키워드 검색에 2026년 Apereo CAS 건이 없음 | NVD API 조회 |
| CVSS | **없음** — 프로젝트가 점수를 발표하지 않음 | Apereo 공지 |
| CISA KEV | **미등재** — 12월 7일 자 카탈로그 1,815건에 Apereo 항목 없음 | KEV 카탈로그 2026.12.07 |
| 국가 공지 | CERT-FR CERTFR-2026-AVI-1150 (2026-09-10), 위험도 "원격 임의 코드 실행" | CERT-FR |
| 실제 악용 | 2026-10-04~09, 3개 조직 (물류·보험·보험) | CrowdStrike CAO |
| 패치 | 7.3.8.3 (2026-09-08 공지). 이후 12월 4일 공지로 7.3.9 / 8.0.5 | Apereo 공지 2건 |

CVE 번호가 없다는 사실은 여기서 장식이 아니다. 취약점 스캐너는 CVE 식별자로 자산을 매칭하고, 패치 관리 도구는 CVSS와 KEV 등재 여부로 기한을 정한다. Apereo가 9월 8일에 냈다고 밝힌 7.3.8.3은 그 도구들 어디에도 "보안 업데이트"로 걸리지 않는다. CrowdStrike가 "CVE가 없어 스캐너와 패치 관리 프로그램이 탐지·우선순위화하기 어려웠을 것"이라고 적은 이유이고, 이 보고서가 CVE 발급을 요청했다고 밝힌 이유다.

## 1. 헤더 한 줄이 지나가는 경로

CAS의 테마 기능은 화면 배색을 바꾸는 부가 기능이 아니다. 로그인 화면·관리 화면·오류 페이지까지 모든 Thymeleaf 뷰가 테마별 템플릿 오버라이드를 가질 수 있고, 어느 테마를 쓸지는 요청마다 결정된다. 그 결정 지점이 취약점의 자리다.

우선 테마 이름을 고르는 순서는 `CasThemesAutoConfiguration`에 고정돼 있다. 쿠키(`CookieThemeResolver`), 세션(`SessionThemeResolver`), 요청 헤더(`RequestHeaderThemeResolver`), 등록 서비스(`RegisteredServiceThemeResolver`), 고정값(`FixedThemeResolver`) 순으로 물어보고, 멀티테넌시가 켜져 있으면 `TenantThemeResolver`가 뒤에 붙는다. 이 사슬을 감싸는 것이 `ChainingThemeResolver`다. 헤더의 파라미터 이름은 기본값이 `theme`이다(`ThemeProperties.java:39`, 기본 테마 이름은 같은 파일 `:24`의 `cas-theme-default`).

헤더를 읽는 코드는 한 줄짜리다.

```java
// RequestHeaderThemeResolver.java (7.3.8.2)
public String resolveThemeName(final HttpServletRequest request) {
    val theme = request.getHeader(this.themeHeaderName);      // :23
    return StringUtils.defaultIfBlank(theme, getDefaultThemeName());
}
```

받은 문자열을 그대로 돌려준다. 사슬을 감싸는 쪽도 마찬가지였다.

```java
// ChainingThemeResolver.java (7.3.8.2) — :40-49
for (val themeResolver : chain) {
    val resolverTheme = themeResolver.resolveThemeName(httpServletRequest);
    if (!resolverTheme.equalsIgnoreCase(getDefaultThemeName())) {
        return resolverTheme;                 // 정의 여부를 묻지 않는다
    }
}
return getDefaultThemeName();
```

기본 테마 이름만 아니면 통과다. 그 이름이 이 배포판에 실제로 존재하는 템플릿 묶음인지, `../../`로 경로를 벗어나는 문자열인지는 확인하지 않는다. 이 값이 다음으로 들어가는 곳이 뷰 계층이다. `ThemeBasedViewResolver.resolveViewName()`이 요청마다 테마 이름을 뽑아 `ThemeViewResolver`를 만들고(팩토리 `create()`는 7.3.8.3 기준 `ThemeViewResolver.java:95-101`), 그 리졸버가 뷰를 로드할 때 테마 이름을 템플릿 이름 앞에 붙인다.

```java
// ThemeViewResolver.configureTemplateThemeDefaultLocation() — 7.3.8.3 :105-115
val baseTemplateName = thymeleafView.getTemplateName();
val templateName = theme + '/' + baseTemplateName;                 // 테마 이름이 템플릿 이름에 섞인다
val path = thymeleafProperties.getPrefix().concat(templateName)...
if (location.exists(applicationContext)) {
    thymeleafView.setTemplateName(templateName);                   // 존재하면 뷰의 템플릿 이름 교체
}
```

여기서 Apereo 공지의 문장이 이어진다. "이 특수한 헤더 값은 뷰 이름의 일부로 Thymeleaf에 도달하고, Thymeleaf의 Webflow 표현식 파서를 호출할 수 있다. 이것이 템플릿 표현식을 제한 없는 Spring 표현식 평가로 바꾸고, 결국 CAS 서비스 계정 권한의 명령 실행으로 이어진다." CAS는 로그인 흐름을 Spring Webflow 4.0.2로 돌리고(`gradle/libs.versions.toml`의 `springWebflow`), 그 뷰는 Thymeleaf가 렌더한다. Webflow 뷰 이름은 표현식 파서를 거치므로, 공격자가 테마 이름 자리에 넣은 표현식이 SpEL로 평가된다.

공개 코드만으로 그 마지막 한 줄, 즉 Thymeleaf 안에서 어느 지점에 표현식이 평가되는지는 특정하지 못했다. Apereo는 9월 8일 공지에서 구성 요소 이름과 순서만 밝히고 세부는 유예 기간 뒤로 미뤘고, 그 기술 상세는 12월 8일 현재까지 공개되지 않았다. 대신 코드에서 확인되는 것은 앞단의 방어 부재다. 쿠키·세션·헤더·서비스·REST·Groovy 어느 경로로 들어온 이름이든, 7.3.8.2의 사슬은 "기본값이 아니면 그대로 통과"였다.

## 2. 익스플로잇 트리거와 세 번의 침입

공격 요청 자체는 눈에 띄지 않는다. 인증 전에 누구나 여는 로그인 엔드포인트에 헤더 하나를 더한 GET이다. CrowdStrike도 최초 침투 지점을 직접 관측하지는 못했고, "세 건 모두 침입자 명령이 Java CAS 프로세스의 자식으로 떴다"는 점과 "한 사건에서는 같은 CAS 인스턴스를 테마 해석 메커니즘의 SpEL 주입으로 다시 익스플로잇했다"는 관측으로 9월 8일 공지와 일치한다고 평가했다.

```bash
# 형태만 옮긴 요청. 실제 페이로드는 Apereo가 유예 기간 뒤로 미뤘다.
curl -s 'https://cas.example.edu/cas/login' -H 'theme: <template expression>'
```

그 다음은 호스트에 이미 있는 도구로 이어진다. 세 사건의 시간대와 행동을 나란히 놓으면 이 캠페인의 성격이 드러난다.

| 구분 | 사건 1 (물류) | 사건 2 (다국적 보험) |
| :--- | :--- | :--- |
| 시각 (UTC) | 10-04 02:26, 약 3시간 | 10-05 03:48~04:57 |
| 착지 환경 | Alpine + BusyBox 컨테이너, Java | Apache Tomcat, `tomcat` 계정 |
| 첫 은신 | BusyBox `ssl_client` 역방향 셸 → `84.75.40[.]95:8443` | SSH 공개키 `root@blackfyre` |
| 주요 행동 | LDAP 디렉터리 덤프, 계정 4개 비밀번호 덮어쓰기, 하위 앱 6개 SSO 티켓 발급 | Oracle MFA DB에서 TOTP 시드 약 9,000개, Kerberos keytab, SAML 서명키, OAuth/JWT 서명 자료 유출 |
| 권한 상승 | CVE-2026-52910 커널 LPE 3회 시도, 전부 실패 | 성공 흔적 없음 |
| 마무리 | 커스텀 ELF `/tmp/poc` 남김 | 80여 개 정리 명령, SSH 키 삭제 |

1번 사건의 역방향 셸은 FIFO 파이프와 BusyBox `ssl_client`를 묶어 TLS로 `/bin/sh`를 넘기는 형태였고, 30초 `sleep` 루프로 끊기면 다시 붙게 짜여 있었다. 커널 LPE는 Ubuntu 24.04의 `6.8.0-136-generic`을 겨냥해 공개 PoC(`6.8.0-139-generic` 대상)를 고쳐 쓴 것이었고, 실패하자 `/tmp/poc.log`를 반복해서 읽으며 바이너리를 고쳐 다시 시도했다. 이때 남은 ELF의 SHA256은 `a69d65015a03d12c92875baf311ff000f7937089aeda55165d17fc1208dacc6b`다.

2번 사건이 이 캠페인의 목적을 가장 선명하게 보여준다. 침입 후 10분 만에 Oracle MFA 데이터베이스에서 TOTP 시드 9,000개를 뽑았다. TOTP 시드는 사용자의 6자리 코드를 만들어내는 씨앗이므로, 이것이 넘어가면 그 사용자들의 2차 인증은 형식만 남는다. 같은 세션에서 SAML IdP 개인키와 OAuth/JWT 서명 자료까지 가져갔으니, CAS가 연동하는 모든 하위 시스템에 대해 토큰을 위조할 수 있는 재료가 한 번에 넘어간 셈이다. 이후 SSH 키(`ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJ4S761MS692NFtPpDpzTws6XRwwLNg9wBPpxDPhCXRr`)를 `tomcat` 계정 `authorized_keys`에 넣고, 기업 프록시를 `HTTP CONNECT`로 통과하는 역방향 SSH 터널(`-R 127.0.0.1:2223:127.0.0.1:22 -p 443`)을 시도했다. 터널은 실패한 것으로 보이지만, 그 과정에서 침입자 인프라의 루트 개인키를 피해자 디스크에 남겼다. OPSEC 실수다.

3번 사건은 흔적을 남기지 않는 쪽으로 진화했다. 10월 9일 01:22부터 02:36까지 74분, 로드밸런서 뒤의 CAS 노드 3대를 상대로 C2 없이, 커스텀 바이너리 없이, 지속성 없이 진행했다. 로드밸런서가 명령을 예측 불가능하게 분산시켰기 때문에 침입자는 모든 명령을 상태 없는 단일 요청으로 만들었다. `id`를 27번 던져 노드를 식별한 뒤, CAS 속성 파일에서 암호화된 자격증명 덩어리를 발견하고 `jar`, `unzip`, `python3`, `jshell`만으로 6분 안에 자체 암호화 클래스를 찾아냈다.

그 과정도 도구 없이 이뤄졌다. `jar tf`로 WAR 안의 JAR 목록을 훑어 프레임워크 라이브러리를 걸러내고, Python 한 줄짜리 명령 7개를 60초 동안 돌려 중첩된 JAR 안에서 `S2Enc` 관련 클래스를 찾았다. 두 번 헛짚은 끝에 `commons-boot-utils-v22x-2.2.x.RELEASE.jar`에서 찾았고, 바이트코드에서 ASCII 문자열을 두 번에 나눠 뽑았다. SpEL 출력 크기 제한 때문에 나눠야 했다는 대목이 이 활동의 성격을 보여준다. 그 문자열에서 메서드 시그니처와 호출 규약을 얻은 뒤, Base64로 인코딩한 JShell 페이로드를 넣어 WAR 안의 클래스를 메모리로만 올리는 커스텀 ClassLoader를 만들고, `S2EncPropertyDecrytingPostProcessor`를 리플렉션으로 호출해 `casadmin` LDAP 바인드 비밀번호를 복호화했다. 디스크에 아무것도 쓰지 않았다.

여기서 주목할 것은 이 클래스가 오픈소스가 아니라는 점이다. 맞춤법이 틀린 식별자(`Decryting`)를 가진 사내 JAR의 클래스를 정확히 겨냥한 페이로드는 문서만 보고 미리 만들 수 없다. 침입자가 그 자리에서 읽고 시험했다는 뜻이고, CrowdStrike가 "에이전트가 환경별 도구를 실시간으로 생성했다"고 평가한 근거다. 이어서 Active Directory로 넘어가 서비스 계정 6개에 Kerberoasting을 시도하고, LAPS 비밀번호와 와일드카드 TLS 인증서 개인키까지 가져갔다. 세 사건 모두 침입자 명령에 거절 문구나 안전 필터 흔적이 없었던 점, 사건을 거듭할수록 정교해진 점을 근거로 CrowdStrike는 커스텀 또는 파인튜닝된 모델(공개 모델로는 `dealignai/MiMo-V2.6-Flash-RL-UNCENSORED`, Zhipu의 `GLM-5.3` 수준)을 중간 신뢰도로 추정한다.

## 3. 9월 9일 커밋이 세운 벽

Apereo의 9월 8일 공지는 패치로 7.3.8.3을 지목하고 세부는 유예 기간 뒤로 미뤘다. 실제 코드에서 이 취약점 계열을 닫는 변경은 9월 9일 커밋 `cf20a111d3`("memoize themes and protect theme caching feeds in unbounded caches")에 들어 있다. 커밋이 바꾼 것은 세 군데다.

| 파일 | 변경 | 의미 |
| :--- | :--- | :--- |
| `ChainingThemeResolver.java` | `isThemeDefined()` 추가, 사슬 통과 조건에 정의 검사 삽입 | 이름이 실제 테마 정의와 맞지 않으면 다음 리졸버로 넘김 |
| `HttpUtils.java` | 요청 헤더 키·값의 `SpringExpressionLanguageValueResolver` 해석 제거 | 아웃바운드 REST 호출 헤더에서 SpEL 평가 경로 제거 |
| `RegisteredServiceThemeResolver.java` | 요청 속성에 해석 결과를 저장 | 요청당 1회 해석, 템플릿 조회마다 반복하지 않음 |

핵심은 `isThemeDefined()`다. 테마 이름을 받으면 `[테마이름].properties` 파일이 설정된 템플릿 프리픽스 루트에 있는지, 없으면 클래스패스 루트에 있는지 확인하고, 둘 다 아니면 그 이름을 버린다. 성공한 이름만 캐시한다. 코드에 붙은 주석은 "성공한 조회만 기록하므로 배포판이 실제로 배포하는 테마 수로 상한이 생긴다"고 적는다. 공격자가 임의 문자열을 계속 넣어도 캐시가 무한히 자라지 않게 한 같은 커밋의 다른 정리와 맞물린다.

같은 커밋이 함께 넣은 테스트가 이 수정이 무엇을 막으려 했는지 그대로 보여준다.

```text
verifyDefinedThemeFromRequestHeader            → theme: custom-theme            → custom-theme
verifyUndefinedThemeFromRequestHeaderIsIgnored → theme: <random UUID>           → cas-theme-default
verifyTraversingThemeFromRequestHeaderIsIgnored→ theme: ../../../../etc/cas/config → cas-theme-default
verifyUndefinedThemeFromRequestHeaderYieldsToRegisteredService                 → 서비스 테마 사용
verifyUndefinedThemeFromRestEndpointIsIgnored  → REST 엔드포인트가 존재하지 않는 이름 반환 → 기본 테마
```

세 번째 줄이 눈에 걸린다. 정의되지 않은 임의 문자열뿐 아니라 `../../../../etc/cas/config` 같은 경로 탈출까지 테스트로 고정했다는 것은, 테마 이름이 템플릿·리소스 경로를 만드는 자리에 그대로 쓰인다는 것을 프로젝트도 인정한 셈이다. 다섯 번째 줄은 Groovy 스크립트나 REST 엔드포인트가 테마 이름을 돌려주는 구성까지 같은 계약 아래로 끌어온다. 이 수정과 함께 8.1.0-RC2 릴리스 노트에는 "요청 헤더·쿠키·세션 값에서 온 이름이 아무 검사 없이 사용되던 틈을 닫는다"는 문장이 들어갔다.

여기서 직접 확인해 둘 것이 있다. 권고 버전인 7.3.8.3 태그에 이 검증이 들어 있는가. 공개 저장소에서 `v7.3.8.2`와 `v7.3.8.3`의 차이는 파일 두 개, 커밋 하나다. `gradle.properties`의 버전 표기와 `gradle/libs.versions.toml`의 Thymeleaf `3.1.3.RELEASE` → `3.1.5.RELEASE` 한 줄이다. `isThemeDefined()`는 7.3.8.3에도, 12월 4일 공지가 지목한 7.3.9와 8.0.4에도 없다. 이 검증이 들어 있는 태그는 아직 릴리스가 아닌 8.1.0-RC2부터 RC4까지다. Thymeleaf 3.1.5는 2026년 4월에 나온 버전이므로 이것이 9월 결함을 직접 겨냥한 변경이라고 보기도 어렵다.

공개 저장소만으로 7.3.8.3이 무엇을 닫았는지 단정할 수 없다는 뜻이다. 유예 기간 뒤 공개될 기술 상세가 나오기 전까지는, 버전 표기 하나를 신뢰하는 대신 헤더를 신뢰 경계 밖 입력으로 다루는 쪽이 안전하다.

## 4. 지금 서버에서 할 일

패치 방향은 두 갈래다. 9월 결함만 보면 7.3.8.3이고, 12월 4일 Apereo가 낸 두 번째 공지까지 포함하면 7.3.x는 7.3.9, 8.0.x는 8.0.5다. 12월 4일 공지는 CAS가 SAML2 아이덴티티 프로바이더이거나 OAuth·OpenID Connect 프로바이더로 동작하는 배포판을 대상으로 하고, 11월 24일부터 접수된 여러 건을 한 번에 고친 릴리스다. 지금 카드를 올린다면 7.3.9 / 8.0.5가 목적지다.

패치와 별개로, 이 취약점의 입구가 HTTP 헤더라는 점은 프록시 한 줄로 줄일 수 있는 위험을 남긴다. 테마 전환이 실제로 필요한 배포판이 아니라면 `theme` 헤더를 경계에서 버리는 편이 낫다.

```nginx
# 로그인 경로로 들어오는 테마 헤더를 무시한다 (테마 미사용 배포판 기준)
map $http_theme $drop_theme { default 1; "" 0; }
if ($drop_theme) { return 400; }   # 또는 proxy_set_header theme "";
```

침해 여부를 보는 쪽은 CAS JVM의 자식 프로세스가 가장 값싼 신호다. 세 사건 모두 침입자 명령이 CAS 프로세스의 자식으로 떴다. `ps -ef --forest`에서 `java` 아래에 `sh`, `bash`, `python3`, `jshell`, `nc`, `openssl s_client`가 붙어 있으면 그 자체가 사건이다. 컨테이너를 최소 구성으로 유지하고 `jshell`·`python3` 인터프리터를 실제로 쓰지 않는 배포판에서는 제거하는 것이 CrowdStrike의 권고이기도 하다. 3번 사건의 리플렉션 복호화가 정확히 그 두 도구로 이뤄졌다.

유출된 재료를 갈아야 패치가 완결된다. 2번 사건 기준으로 TOTP 시드 9,000개가 넘어갔으므로 해당 사용자들은 재등록이 필요하고, SAML IdP 개인키·OAuth/JWT 서명 자료·Kerberos keytab·와일드카드 TLS 인증서 개인키는 전부 교체 대상이다. CAS 속성 파일의 암호화에 쓰는 키(S2Enc 계열)와 `casadmin`류 바인드 계정 비밀번호도 함께 봐야 한다. 서버 쪽에서는 `authorized_keys`에 `blackfyre` 문자열이나 위 ed25519 키가 있는지, `/tmp/poc`, `/tmp/poc.log`, `/tmp/.x2`가 남아 있는지, NFS 마운트에 `.vault`·SQL 덤프·속성 파일이 방치돼 있는지 확인한다. 3번 사건의 AD 자격증명과 LAPS 비밀번호는 그런 파일에서 나왔다.

마지막으로 이 캠페인이 남긴 판단거리. 침입자는 취약점을 찾아 헤매지 않았다. 9월에 공개됐지만 CVE가 없어 패치 목록에 뜨지 않는 결함을 골라, 세 조직에서 같은 방식으로 성공했다. 결함을 닫는 일과 그 결함이 자산 관리 도구에 보이게 만드는 일은 별개이고, 이번에는 후자가 없어서 전자가 늦었다.
