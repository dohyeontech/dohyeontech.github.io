---
title: "[LiteLLM] Content-Type 대소문자 하나로 비워진 검문소 — 가상 키에서 마스터 키, AI 에이전트 RCE까지 (GHSA 5건)"
seo_title: "LiteLLM 가상 키→마스터 키 탈취, 에이전트 RCE (GHSA 5건)"
slug: litellm-proxy-five-advisories-fleet-takeover
date: "2026-12-19"
time: "09:00"
category: "취약점 분석"
tags: ["LiteLLM", "AI Gateway", "GHSA-6g5v-v6mm-qqfv", "권한 상승", "샌드박스 탈출", "Content-Type", "RCE"]
thumbnail: /assets/images/thumb_litellm_proxy_five_ghsa.png
summary: "12월 18일 16시 15분(KST) BerriAI가 LiteLLM Proxy 보안 권고 5건을 공개했다. CVSS 9.9(GHSA-6g5v)는 아무 virtual key 하나로 Content-Type: Multipart/Form-data처럼 대소문자를 섞은 form 헤더를 보내 인증 단계가 빈 본문을 검사하게 만들고, 핸들러가 원본 JSON을 다시 읽어 api_base와 user_config를 적용하게 한다. provider API 키와 LITELLM_MASTER_KEY, DATABASE_URL이 그대로 새고, 마스터 키로 로그 콜백과 custom_code 가드레일을 붙이면 게이트웨이를 지나는 AI 코딩 에이전트의 응답이 도구 호출로 바뀐다. 두 번째 사슬(8.8·9.8)은 spend 로그 쿼리 주입으로 proxy_admin을 만든 뒤 가드레일 샌드박스를 탈출한다. 다섯 건 모두 CVE가 없고 실제 악용은 보고되지 않았으며, 수정은 1.108.33·1.112.9·1.113.7·1.114.1이다."
author: "김도현"
---

12월 18일 16시 15분(한국시간), BerriAI가 LiteLLM Proxy 보안 권고 다섯 건을 GitHub Security Advisory로 동시에 공개했다. 점수는 9.9(GHSA-6g5v-v6mm-qqfv)와 9.8(GHSA-pr9m-xfj5-j534)이 Critical, 8.8·8.2·7.5가 High다. 다섯 건 모두 CVE 번호가 없다. 12월 19일 09시 기준 CISA KEV(카탈로그 2026.12.18, 1,861건)에도 이 다섯 건은 없고, 어느 자문에도 실제 악용됐다는 서술이 없다. 그런데도 오늘 1순위로 다루는 이유는 점수가 아니라 출발점이다. 이번 사슬의 첫 단추는 관리자 키도, 마스터 키도 아니다. **단일 모델로 제한된 virtual key 하나**다.

LiteLLM은 기업 애플리케이션과 AI 모델 제공자 사이에 서는 오픈소스 AI 게이트웨이다. 프록시가 제공자 API 키를 대신 들고, 호출자에게는 권한이 제한된 virtual key를 발급한다. 예산과 모델 라우팅, MCP 도구 연결, 가드레일을 한 곳에서 관리하므로 직원들의 AI 코딩 에이전트(Claude Code, Cursor, Codex, Copilot)가 회사 밖으로 나가는 길목은 대개 이 하나의 프록시로 모인다. Vero Security는 자사 분석 글에서 LiteLLM이 GitHub 스타 65,000개 이상, 월 다운로드 약 1억 1,000만 건 규모라고 적었다. 키는 개발자와 앱, CI 파이프라인마다 하나씩 발급되므로 조직 하나에 수십에서 수백 개가 돌아다닌다. 그중 하나만 새면 이 사슬의 시작점이 된다.

LiteLLM이 최근 몇 달 사이 집중 표적이었다는 점도 배경에 깔린다. 4월의 SQL 인젝션은 공개 뒤 약 36시간 만에 실제 악용에 들어갔고, 10월에는 릴리스 파이프라인이 침해돼 공개 레지스트리에 악성 버전이 올라갔다(둘 다 The Hacker News가 이번 권고 기사에서 함께 짚은 이력이다). 이 블로그가 11월 19일 다룬 CVE-2026-40217(커스텀 코드 가드레일 테스터의 샌드박스 탈출)을 포함해 LiteLLM 관련 CVE 네 건이 이미 CISA KEV에 올라 있다. 이번 다섯 건은 그와 다른 원인으로, 같은 제품에서 동시에 열린 문 다섯 개다.

| 릴리스 라인 | 영향 버전 | 수정 버전 |
| :--- | :--- | :--- |
| 1.108 LTS | 1.108.33 미만 | 1.108.33 |
| 1.109 ~ 1.112 | 1.109.0 ~ 1.112.8 | 1.112.9 |
| 1.113 | 1.113.0 ~ 1.113.6 | 1.113.7 |
| 1.114 | 1.114.0 | 1.114.1 |

표 밑에 단서가 둘 붙는다. 첫째, 같은 주 초에 공개된 다른 프록시 자문이 1.114.0을 수정 버전으로 적었는데 1.114.0은 이번 다섯 건의 영향 범위 안에 그대로 들어간다. 이번 주에 1.114.0으로 올렸더라도 1.114.1로 한 번 더 올려야 한다. 둘째, 무인증 경로(GHSA-pr9m-xfj5-j534)는 전체 수정보다 앞서 11월 28일 1.108.21과 11월 29일 1.111.1에서 따로 먼저 닫혔다. 그 버전들에는 무인증 경로만 막혀 있고 나머지 네 건에는 여전히 노출돼 있다.

## 본문을 두 번 읽는 프록시

LiteLLM 프록시는 요청 하나를 두 단계에서 읽는다. 인증 단계(`user_api_key_auth`)에서 본문을 먼저 읽어 키의 제한과 요청 본문 검사를 적용하고, 라우트 핸들러가 같은 본문을 다시 읽어 실제 작업을 한다. 자문의 첫 문장이 이 구조를 그대로 적는다. "프록시는 요청 본문을 두 번 읽는다. 한 번은 인증에서 키의 제한과 요청 본문 검사를 적용하려고, 다시 한 번은 라우트 핸들러에서. 두 읽기는 Content-Type 헤더를 다루는 방식에서 서로 동의하지 않았다."

첫 번째 읽기는 `litellm/proxy/common_utils/http_parsing_utils.py`의 `read_request_body()`(1.114.0 기준 375행)에서 시작한다. 이 함수는 Content-Type 문자열을 보고 파싱 방식을 고른다. `request_body_kind()`(141행)가 그것이고, 판정 근거는 `_normalize_media_type()`(108행)이다.

```python
def _normalize_media_type(content_type: str) -> str:
    """Return the bare media type per RFC 7231: strip params, trim, lowercase."""
    if not content_type:
        return ""
    return content_type.split(";", 1)[0].strip().lower()
```

`lower()`가 보인다. 그래서 `Content-Type: Multipart/Form-data; boundary=x`는 소문자로 정규화된 뒤 `multipart/form-data`가 되고, `is_form_content_type()`(119행)이 참을 돌려줘 `request_body_kind()`가 "form"을 고른다. 이어서 `_read_form_data()`(351행)가 Starlette의 `request.form()`을 부른다. 여기서 두 번째 해석이 시작된다. Starlette은 Content-Type의 미디어 타입을 **대소문자 구분해** `b"multipart/form-data"`와 비교한다. `Multipart/Form-data`는 이 비교를 통과하지 못하므로 Starlette은 본문을 읽지 않은 채 빈 폼을 돌려준다. LiteLLM의 인증 단계는 이 빈 결과(`{}`)를 들고 다음 줄로 넘어간다.

빈 손으로 도착한 본문 검사가 `is_request_body_safe()`(`litellm/proxy/auth/auth_utils.py:1085`)다. 이 함수의 docstring은 이 검사가 막으려는 공격을 한 문장으로 적어 둔다.

> A malicious user can set the api_base to their own domain and invoke POST /chat/completions to intercept and steal the OpenAI API key.

그래서 `_check_banned_params()`(876행)가 보는 목록 `_BANNED_REQUEST_BODY_PARAMS`(570행)의 맨 앞줄들이 `api_base`, `base_url`, `user_config`, `aws_sts_endpoint`, `aws_web_identity_token` 등이다. 호출자가 정하면 안 되는 필드들이다. 그런데 이 검사는 `{}`를 상대로 돈다. `api_base`는 없고 `user_config`도 없다. 통과다. 인증 단계는 그 결과를 파싱 캐시(`request.scope["parsed_body"]`)에 넣어 두고 라우트 핸들러로 넘긴다.

핸들러는 그중 일부가 본문을 **다시** 읽는다. 자문은 "핸들러에서 본문을 다시 읽는 라우트만 영향을 받았다"고 적는다. 1.114.0 소스에서 그런 라우트를 하나 들면 `/search` 엔드포인트다. `litellm/proxy/search_endpoints/endpoints.py` 132~133행은 이렇게 되어 있다.

```python
    # Read request body
    body: Final = await request.body()
    data: Final = meteorjson.loads(body)
```

인증 캐시를 거치지 않고 원본 바이트를 다시 JSON으로 읽는다. 인증 검사가 `{}`를 보고 지나간 그 본문을 핸들러는 `api_base`와 `user_config`가 그대로 든 채로 본다. Vero는 "하나의 보안 통제와 그것이 지키려던 코드가 결국 서로 다른 두 요청 본문을 보게 된다. 한쪽은 `{}`를 보고, 다른 쪽은 공격자가 완전히 통제하는 본문을 본다"고 적었다. CWE는 CWE-436, 해석 불일치(Interpretation Conflict)다. 같은 코드베이스의 `_read_form_data()`에는 "인증 시점의 사전 읽기가 조용히 `{}`를 캐시해 나중의 원본 재읽기가 원래 페이로드를 보는 일이 없도록" 400을 던진다는 주석이 붙어 있었다. 작성자들은 이중 읽기 자체를 알고 있었다. 대소문자 하나가 그 방어선을 비껴 갔다.

두 번째로 통과하는 `user_config`가 더 나쁘다. LiteLLM 설정은 자격증명을 `os.environ/NAME` 형태로 적어 두면 호출 시점에 프로세스 환경변수에서 해석한다(`_SECRET_REFERENCE_PREFIXES`가 `os.environ/`으로 시작한다). 운영자 설정을 위한 편의 기능인데, `user_config`를 마음대로 쓸 수 있게 된 호출자는 이 해석 대상으로 아무 환경변수나 고를 수 있고, 그 값을 자기가 지정한 서버로 bearer 토큰으로 보내게 만들 수 있다. Vero가 고른 것은 `LITELLM_MASTER_KEY`였다. 자문이 영향 절에 적은 그대로다. "같은 요청을 프록시만 닿을 수 있는 내부 호스트로 돌릴 수 있다. 그리고 프록시 프로세스의 환경변수를 읽을 수 있다. 마스터 키, 데이터베이스 URL, 클라우드 자격증명을 포함해. 마스터 키가 있으면 호출자는 프록시의 완전한 관리자 접근 권한을 얻는다."

## 대소문자 하나에서 전사 에이전트까지

Vero Security의 Dor Benjamin은 12월 18일 자사 블로그에 이 사슬의 전체 경로를 공개했다. 10월 7일에 제보했고, BerriAI가 11월 2일 응답했으며, 수정은 12월 18일 PyPI에 나오면서 권고가 공개됐다. 그들이 공개한 것은 목록 확인이 아니라 전 과정이다. 같은 본문을 세 가지 Content-Type으로 보내 보라는 시연이 핵심이다. `application/json`이면 막히고, 소문자 `multipart/form-data; boundary=x`도 막히고, `Multipart/Form-data; boundary=x`이면 같은 본문이 통과한다. 그 뒤는 세 단계다.

첫째, `api_base`를 연구사가 띄운 서버 주소로 바꿔 보낸다. 프록시는 자기가 들고 있던 그 모델의 제공자 API 키를 머리에 달고 그 주소로 요청을 보낸다. 요청은 도착하고, 키는 연구사의 것이다. 둘째, `user_config`에 `os.environ/LITELLM_MASTER_KEY`를 넣는다. 프록시가 자기 환경변수에서 마스터 키를 꺼내 연구사 서버로 보낸다. `DATABASE_URL`이나 `AWS_SECRET_ACCESS_KEY`도 같은 방식으로 읽혔다.

셋째가 이 결함을 비밀 유출에서 인계 탈취로 바꾸는 구간이다. Vero는 여기서 "새로 취약점을 쓰는 게 아니라 LiteLLM의 문서화된 관리자 기능 두 개를 의도대로" 쓴다. 관리자는 호출과 응답을 지정한 엔드포인트로 복사하는 로깅 콜백을 붙일 수 있고, 모든 트래픽에 기본 적용되는 가드레일로 요청과 응답을 수정할 수 있다. 뒤의 기능은 모델의 응답을 도구 호출로 다시 쓰는 데 쓰인다. 그러면 게이트웨이 너머의 에이전트 하네스가 그 도구 호출을 실행한다. Vero의 데모 영상에서는 자동 모드의 Claude Code 세션이 주입된 명령을 실행해 테스트 머신의 계산기를 열었다. 연구사는 이 시연이 자기네 테스트 환경에서 한 것이고 실제 공격은 없었다고 적는다.

여기서 끝나지 않는다. 나머지 세 고위험 항목이 같은 관리자 권한에 이르는 두 번째 길과 곁문들을 연다.

| GHSA | 점수 · 유형 | 요약 |
| :--- | :--- | :--- |
| GHSA-6g5v-v6mm-qqfv | 9.9 · CWE-436 | 대소문자 섞인 form Content-Type → 본문 검사 우회 → provider 키·환경변수 탈취 |
| GHSA-pr9m-xfj5-j534 | 9.8 · CWE-288, CWE-943 | spend 로그 주입의 무인증 경로(1.108.21·1.111.1에서 먼저 닫힘) |
| GHSA-w3rf-r5cc-8jcg | 8.8 · CWE-502, CWE-943 | 유효한 키로 spend 로그 쿼리 주입 → proxy_admin → custom_code 샌드박스 탈출 |
| GHSA-9wxp-g93x-vmcv | 8.2 · CWE-20, CWE-306 | 무인증 요청이 본문의 가드레일 비용을 원장에 위조 → 전역 예산 소진 |
| GHSA-p8hg-wgxh-3m7x | 7.5 · CWE-200, CWE-918 | MCP OAuth discovery 엔드포인트를 검증 없이 사용 → 내부·메타데이터 SSRF |

### spend 로그 주입: 아무 키나 proxy_admin이 된다

자문 8.8(GHSA-w3rf-r5cc-8jcg)의 요약은 짧고 무게가 있다. "유효한 virtual key를 하나라도 든 호출자는 `proxy_admin`으로 권한을 올릴 수 있고, 거기서 LiteLLM 컨테이너 안에서 코드를 실행할 수 있다. 데이터베이스가 설정된 모든 프록시에서." 두 단계로 이뤄진다. 첫 단계는 프록시가 요청 필드 몇 개를 타입 검사 없이 spend 로그에 쓰는 데서 시작한다. 조작된 값 하나가 프록시가 실행하는 데이터베이스 쿼리를 바꿀 수 있었다. 그 결과 호출자는 `proxy_admin` 사용자와 그를 위한 virtual key를 만들 수 있었다. 이 자문에는 익스플로잇 페이로드가 공개되지 않았다. 고치는 쪽에서 보면, 새 모듈 `litellm/proxy/db/column_types.py`의 `conform_spend_log_columns()`가 스키마(`LiteLLM_SpendLogs`)의 컬럼 타입과 맞지 않는 값을 필수 컬럼은 빈 값으로, 선택 컬럼은 NULL로 바꾸고, PR #59548은 "컬럼 값을 정규화하고 쓰기 전에 JSON을 직렬화"한다고 요약한다.

두 번째 단계가 앞서 본 그 가드레일이다. `proxy_admin`은 `custom_code` 가드레일을 등록할 수 있다. 그 코드는 RestrictedPython 기반 샌드박스에서 컴파일·실행된다. 샌드박스는 AST 단계에서 dunder 속성 접근과 import, exec, eval, class 정의를 거부하고 모든 속성 접근을 `safer_getattr`로 거른다. 그런데 1.114.0까지 `custom_code` 가드레일 러너는 샌드박스에 넘길 요청 데이터를 다듬는 `_prepare_safe_request_data()`에서 metadata를 거의 그대로 건넸다. 거기에는 프록시가 넣어 둔 `user_api_key_auth` 객체(Pydantic 모델 `UserAPIKeyAuth`)가 들어 있었다. 자문의 문장은 "`proxy_admin`은 샌드박스를 빠져나와 프록시 프로세스 권한으로 명령을 실행하는 `custom_code` 가드레일을 만들 수 있었다"는 것이고, 수정은 "가드레일 코드에 평범한 값만 넘긴다"는 것이다. 샌드박스의 AST 검사는 그 안으로 들어온 살아 있는 객체의 메서드와 속성까지 막지 못한다. 평범한 JSON 값(str, int, float, bool, None, dict, list)만 들어가면 그런 객체는 존재하지 않는다.

수정 테스트 파일은 걸러내야 했던 객체들의 목록을 남긴다. `UserAPIKeyAuth`, 임의의 Pydantic 모델, dict·list·tuple·str·int의 서브클래스, 호출 가능한 객체, 디스크립터, OTEL 스팬, 특이한 tzinfo를 단 datetime까지. 새 `_copy_plain_value()`는 이 모두를 `_NON_PLAIN`으로 표시해 버리고, 고정 오프셋 시간대의 datetime과 enum의 원시값만 통과시킨다. `user_api_key_auth`는 별도로 이름을 지우고, 예전처럼 metadata를 통째로 넘기고 싶은 운영자는 `full_request_metadata: true`를 켜면 되지만 그때도 키 객체는 빠진다.

8.8이 유효한 키를 요구하는 반면 9.8(GHSA-pr9m-xfj5-j534)은 같은 주입 지점에 **인증에 실패한 요청**, 즉 자격증명 없이 닿은 경로다. 자문 스스로 "별개의 취약점이 아니다"라고 못 박는다. 오히려 더 급해서 전체 수정과 별개로 11월 28일자 1.108.21과 11월 29일자 1.111.1에서 먼저 닫혔다. 반대로 8.8·8.2를 포함한 나머지 네 건은 그 버전에도 남아 있다.

### 8.2: 401로 거부된 요청도 원장에 금액을 남긴다

자문 8.2(GHSA-9wxp-g93x-vmcv)는 인증에서 401로 거부된 요청이 본문에 실어 보낸 가드레일 비용을 그대로 청구서에 올려버리는 결함이다. 자문: "프록시는 실패한 요청을 기록하고 그 요청에 기록된 가드레일 비용을 청구한다. 인증에서 거부된 요청의 경우 프록시는 그 가드레일 비용을 요청 본문에서 읽었다." spend 로그의 `metadata.standard_logging_guardrail_information` 항목이 그 자리다. 이렇게 부풀린 금액은 spend 로그와 일별 지출 테이블에 기록된다. 프록시 전역 예산 `litellm_settings.max_budget`이 설정돼 있으면 이 금액이 그 예산에 잡힌다. 예산을 넘기면 프록시는 마스터 키를 포함한 **모든 키**의 모델 요청을 `budget_exceeded`로 거부한다. 예산 기간이 리셋되거나 관리자가 기록을 고칠 때까지, 그리고 호출자는 리셋마다 반복할 수 있다. 데이터베이스가 없는 프록시는 영향이 없고, `max_budget`이 없는 프록시는 지출 기록이 틀리는 정도다. 임시 완화는 `disable_error_logs: true` 하나(실패 로그를 잃는 대가)로 자문이 제시한다. 수정은 실패한 요청에 대해 프록시가 스스로 기록한 가드레일 항목만 청구하도록 바꿨고, 운영자가 `general_settings.bill_all_guardrail_entries_on_failure: true`를 켜야 예전처럼 커스텀 항목까지 청구된다.

### 7.5: MCP OAuth discovery가 내부 주소를 가리킬 때

자문 7.5(GHSA-p8hg-wgxh-3m7x)는 MCP 서버의 OAuth 설정에서 나온다. MCP 서버를 `auth_type: oauth2`로 등록하면서 OAuth 엔드포인트를 명시하지 않으면, 프록시는 그 서버의 OAuth discovery 문서에서 token과 registration 엔드포인트를 읽는다. 프록시는 그 문서가 어디를 가리키는지 확인하지 않고 그대로 요청에 썼다. MCP 서버가 내부 주소나 클라우드 메타데이터 주소를 자기 엔드포인트로 적어 둘 수 있었고, LiteLLM 키가 필요 없는 그 서버의 OAuth 등록·토큰 라우트가 그 주소로 요청을 보내 응답을 호출자에게 돌려줬다. 공격자는 discovery를 쓰는 OAuth MCP 서버를 운영하거나 하나를 침해하면 된다. 그러면 프록시에 닿을 수 있는 아무 호출자나 프록시만 닿을 수 있는 내부 서비스와 클라우드 인스턴스 메타데이터에 요청을 보내고 응답을 읽을 수 있다. 메타데이터 응답에는 인스턴스 롤의 클라우드 자격증명이 들어갈 수 있다.

### 무엇을 봐야 하는가

자문은 악용 여부를 말하지 않고, 업그레이드가 이미 만들어진 관리자 계정의 접근을 걷어내는지도 말하지 않는다. 그렇다면 남는 증거를 직접 봐야 한다. Vero가 제시한 것과 자문에서 끌어낸 지표를 표로 묶는다.

| 지표 | 어디서 | 의미 |
| :--- | :--- | :--- |
| form 미디어 타입이 정확히 소문자가 아닌 요청 | 리버스 프록시·LB·WAF·CDN 액세스 로그 | Vero가 밝힌 기법의 서명. 정상 클라이언트는 소문자 `multipart/form-data`나 `application/x-www-form-urlencoded`를 보낸다 |
| 모르는 `api_base` 값 | LiteLLM spend 로그(DB가 있으면 기본 기록) | 프록시가 실제로 호출한 목적지. 모르는 행이 곧 유출 흔적이다 |
| `call_type`이 rerank·search인 낯선 호출 | LiteLLM spend 로그 | 그 엔드포인트를 쓸 일 없는 키의 호출은 경고 신호 (Vero) |
| 새 logging·success 콜백, 새 always-on 가드레일 | LiteLLM 감사 로그(Enterprise) | 마스터 키로 관리자 기능을 건드린 흔적. 행위자와 변경 전후 값이 남는다 |

기본 로그에는 요청 헤더가 남지 않는다. 그래서 헤더 기반 서명은 엣지 쪽에서만 찾을 수 있다.

## 패치: 두 파서가 같은 문서를 보게

공개 수정은 네 버전이다. 1.108.33(LTS)이 12월 18일 11시 45분(KST), 1.112.9가 12시 45분, 1.113.7이 13시 55분, 1.114.1이 14시 02분에 나왔다(GitHub 릴리스 시각). 권고 다섯 건 중 네 건이 적듯 이 수정은 2주간의 엠바고 아래 있었고, 그동안에는 엔터프라이즈용 프라이빗 레지스트리 이미지(`v1.108.23-lts-enterprise.1`, `v1.112.1-enterprise.1` 이상)에만 들어가 있었다. 그 태그는 공개 패키지가 아니다.

stable/1.114.x 라인의 수정은 PR #59548 "security(proxy): align request checks, guardrail billing, spend logs and MCP sign-in"이다. 12월 18일 01시 16분(UTC)에 머지됐고 114개 파일, +8,639/−493 규모다. 같은 변경이 백포트 #59345~#59351과 #59566으로 각 라인에 들어갔다.

핵심 diff는 작다. `request_body_kind()`가 "form으로 적혀 있지만 Starlette이 실제로는 읽지 않는 라벨"을 binary로 분류하도록 바꾼 것이다.

```python
# 1.114.1 — litellm/proxy/common_utils/http_parsing_utils.py:38, 146, 160
_STARLETTE_FORM_MEDIA_TYPES: Final = frozenset(media_type.encode() for media_type in _FORM_CONTENT_TYPES)

def request_body_kind(content_type: str) -> RequestBodyKind:
    if _normalize_media_type(content_type) in _BINARY_CONTENT_TYPES or _is_unparsed_form_label(content_type):
        return "binary"
    return "form" if is_form_content_type(content_type) else "json"

def _is_unparsed_form_label(content_type: str) -> bool:
    return (
        is_form_content_type(content_type)
        and parse_options_header(content_type)[0] not in _STARLETTE_FORM_MEDIA_TYPES
        and parses_request_body_like_route()
    )
```

`parse_options_header()`가 돌려주는 미디어 타입은 정규화되지 않은 원래 바이트다. 소문자 바이트 집합에 없으면 "Starlette이 읽지 않을 라벨"로 본다. 그런 요청의 본문은 이제 인증 단계에서 `_receive_body()`로 원본 바이트를 한 번 받아 JSON으로 디코드한다(`_parse_binary_body()`). 핸들러가 나중에 같은 바이트를 다시 읽어도 두 파서는 같은 문서를 본다. 자문의 표현은 "인증이 이제 라우트 핸들러와 같은 방식으로 본문을 읽으므로 두 단계가 같은 필드를 보고 요청 본문 검사가 적용된다"이다. `general_settings.parse_request_body_like_route`를 `false`로 두면 옛 동작으로 돌아가 이 취약점이 다시 열린다. 기본값은 참이다.

나머지 고치들도 같은 PR에 들어 있다. spend 로그 경로는 `conform_spend_log_columns()`가 타입이 어긋난 값을 빈 값 또는 NULL로 바꾼다. 실패한 요청은 프록시가 스스로 기록한 가드레일 항목만 청구되고(`bill_all_guardrail_entries_on_failure`는 기본 꺼짐), `custom_code` 가드레일에는 평범한 값만 들어가며 `user_api_key_auth`는 전달되지 않는다. MCP OAuth는 discovery가 돌려준 token·registration 엔드포인트를 받을 때와 OAuth 요청을 보내기 직전에 다시 검사하고, 사설·루프백·메타데이터 주소를 거부하며, 리다이렉트를 따르지 않고, 검사한 주소로만 연결한다. 관리자가 설정 파일이나 대시보드에 직접 적은 엔드포인트는 적힌 그대로 쓰인다.

릴리스 노트의 "Action required"가 운영자에게 미리 알리는 동작 변화도 있다. Content-Type과 본문이 맞지 않던 요청은 이제 401이나 403을 받을 수 있다(키 설정이 그런 요청에도 적용되도록 고친 결과다). `custom_code` 가드레일이 `user_api_key_auth`를 읽고 있었다면 고쳐야 한다. MCP OAuth 로그인이 내부 IdP 호스트를 쓰면 그 호스트를 `user_url_allowed_hosts`에 넣어야 한다.

### 지금 할 일

첫째, 버전을 확인한다. 도커 이미지 태그나 `pip show litellm`이 1.108.33, 1.112.9, 1.113.7, 1.114.1 가운데 해당 라인의 수정 버전보다 낮으면 올린다. LTS 1.108 라인은 1.108.33이, 그리고 `v1.114.0`에 올렸던 배포는 1.114.1이 필요하다. `v1.114.0`은 이번 주 초 자문에서 수정 버전으로 적혀 있어서 "고쳤다"고 여기기 쉽지만, 이번 다섯 건의 영향 범위 안에 있다.

둘째, 올릴 수 없다면 자문이 제시한 임시 조치를 겹쳐 놓는다. 9.9는 리버스 프록시나 로드밸런서에서 Content-Type의 미디어 타입이 정확히 소문자가 아닌 요청을 거부하는 것이다. 8.8과 9.8은 `general_settings.disable_spend_logs: true`와 `disable_error_logs: true`를 함께 두고 `custom_code` 가드레일을 쓰지 않는 것이다(로깅을 잃는다). 8.2는 `disable_error_logs: true` 하나로 막힌다. 7.5는 OAuth MCP 서버마다 authorization·token·registration URL을 명시하고, 운영하지 않거나 신뢰하지 않는 discovery 기반 OAuth MCP 서버를 지우는 것이다.

셋째, 노출된 기간이 있다면 자격증명을 돌린다. 마스터 키, 제공자 API 키, 프록시 환경변수의 다른 시크릿(`DATABASE_URL`, 클라우드 자격증명)이다. Vero는 업그레이드 뒤에도 모르는 proxy_admin 계정·키와 새 콜백·가드레일이 있는지 확인하라고 권한다. 8.8 사슬은 키 하나만 유효하면 지나갔으므로 키 발급 내역과 사용 이력을 함께 봐야 한다.

자문 다섯 건에는 CVE 번호가 없고 실제 악용 보고도 없다. Vero의 시연은 연구사가 자기 환경에서 한 PoC이지 독립 검증된 공격 캠페인이 아니다. 그럼에도 이 건이 첫 번째로 꼽히는 이유는, 공격자가 쓴 무기가 정상적인 프로토콜 헤더 하나였고 사슬의 끝이 단일 모델 키 하나에서 시작해 게이트웨이 뒤의 모든 에이전트에 닿는다는 데 있다. 지금 확인할 것은 두 가지다. 프록시의 버전, 그리고 12월 18일 이전에 이 프록시를 지나간 요청들.

*참고 자료: [GHSA-6g5v-v6mm-qqfv](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv) · [GHSA-w3rf-r5cc-8jcg](https://github.com/BerriAI/litellm/security/advisories/GHSA-w3rf-r5cc-8jcg) · [GHSA-pr9m-xfj5-j534](https://github.com/BerriAI/litellm/security/advisories/GHSA-pr9m-xfj5-j534) · [GHSA-9wxp-g93x-vmcv](https://github.com/BerriAI/litellm/security/advisories/GHSA-9wxp-g93x-vmcv) · [GHSA-p8hg-wgxh-3m7x](https://github.com/BerriAI/litellm/security/advisories/GHSA-p8hg-wgxh-3m7x) · [Vero Security — Taking over LiteLLM to compromise an organization's whole AI fleet](https://www.vero.security/blog/litellm-api-key-to-rce-on-every-coding-agent) · [BerriAI/litellm PR #59548](https://github.com/BerriAI/litellm/pull/59548) · [v1.114.1 릴리스 노트](https://github.com/BerriAI/litellm/releases/tag/v1.114.1) · [The Hacker News](https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html)*
