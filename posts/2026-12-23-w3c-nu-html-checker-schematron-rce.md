---
title: "[침해 분석] W3C HTML 검증기가 32시간 열렸다 — 요청이 고른 Schematron 스키마가 서버 명령으로 (GHSA-h42g-x9f9-rgvr)"
seo_title: "W3C HTML 검증기 32시간 침해 — Nu HTML Checker Schematron RCE"
slug: w3c-nu-html-checker-schematron-rce
date: "2026-12-23"
time: "09:00"
category: "침해 분석"
tags: ["W3C", "Nu HTML Checker", "GHSA-h42g-x9f9-rgvr", "Schematron", "XSLT", "Saxon", "RCE", "CWE-73", "vnu", "W3C 침해"]
thumbnail: /assets/images/thumb_w3c_vnu_rce.png
summary: "12월 19~20일 공격자가 W3C 내부망에 들어와 32시간 동안 계정 비밀번호 해시 디렉터리와 내부 데이터베이스, 직원·이사회 메일함, 소스코드 저장소를 읽을 수 있는 위치에 있었다. 들어온 문은 W3C HTML 검증기를 굴리는 오픈소스 Nu HTML Checker였다. 서비스의 schema·preset 요청 파라미터가 임의 URL(심지어 data: URL)을 받아 스키마로 컴파일했고, 번들된 jing이 Schematron 스키마를 XSLT로 바꿔 Saxon 9.1에 넘기면 XPath가 java.lang.Runtime.exec()까지 불렀다. GHSA-h42g-x9f9-rgvr, CVSS 3.1 9.8, CVE 없음. 12월 20일 수정 커밋 셋이 요청 스키마 로딩과 jing Schematron, Saxon을 모두 걷어냈고 26.12.22로 배포됐다. 23일 오전 9시 현재 validator.w3.org/nu는 여전히 오프라인이다. 취약 코드 경로와 패치 diff, 검증기를 운영하던 이가 지금 해야 할 일을 정리한다."
author: "김도현"
cover: /assets/images/thumb_w3c_vnu_rce.png
---

## 검증기가 내부망의 문이었다

12월 21일, W3C는 자사 블로그에 「Security incident of 19–20 December 2026」이라는 제목의 사고 보고서를 게시했다. 작성자는 시스템 담당 디렉터 Vivien Lacourba다. 보고서에 따르면 공격자는 12월 19일부터 20일 사이 W3C 내부 인프라 일부에 무단 접근했다. W3C는 20일 침입을 탐지해 같은 날 공격자 접근을 끊었고, 20일 16시 40분(UTC) 이후로는 공격자 활동이 관측되지 않았다고 적었다. 그 전까지 공격자는 내부 시스템에서 32시간을 움직였다.

들어온 문은 W3C의 공개 웹 서비스 하나, HTML 검증기(validator.w3.org/nu)를 굴리는 오픈소스 **Nu HTML Checker**였다. W3C는 침입에 이용된 결함의 GitHub 보안 권고 번호로 GHSA-h42g-x9f9-rgvr을 명시했다. 공격자는 19일 이 서비스를 통해 검증기 서버에서 명령을 실행했고, 그곳에서 찾은 SSH 키와 시스템 암호를 밟아가며 내부 시스템으로 이동했다. 설정 관리 시스템과 백업 시스템이 쓰는 자격증명까지 그 과정에서 나왔고, 결과적으로 다수의 서버와 설정 관리 시스템, 소스코드 저장소에 대한 읽기 권한을 얻었다. W3C는 발견의 실마리로 자사가 만들지 않은 액세스 토큰에 대한 경보를 꼽았다.

영향 범위는 W3C가 공개한 범주로 이렇다. 공격자는 W3C 계정 자격증명을 저장하는 디렉터리를 복사했고, 그 안의 비밀번호는 해시 형태였다는 설명이 붙는다. 내부 데이터베이스(회원 및 참가자 기록 포함), 직원과 이사회의 메일함 여러 개(복사 또는 열람), 내부 문서와 지원 티켓(회원 전용·이사회 문서 일부 포함), 내부 저장소의 소스코드와 설정, 서버 간 보안 통신에 쓰는 자격증명도 읽을 수 있는 범위에 있었다. W3C는 이 모든 것을 노출된 것으로 간주한다고 적었다. 공격자는 탈취한 메일에서 결제·은행·암호화폐 관련 단어를 검색했다. 금전적 동기가 의심되는 대목이다. 현재까지 정보가 악용됐다는 증거는 없고, W3C 시스템에서 메일을 보낸 흔적도 없으며, W3C 명세서와 발행 문서는 변경되지 않은 것으로 확인됐다. W3C는 모든 계정 비밀번호를 초기화했고, 재사용 중인 다른 서비스의 비밀번호도 바꾸라고 권고했다.

## 권고는 12월 22일, 이름은 GHSA-h42g-x9f9-rgvr

Nu HTML Checker의 보안 권고는 [GHSA-h42g-x9f9-rgvr](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr) "Remote code execution in the checker service through request-supplied schemas"다. 12월 22일 10시 54분(UTC) validator/validator 저장소 메인테이너 sideshowbarker가 게시했다. 심각도는 Critical, CVSS 3.1 점수는 9.8이다. 벡터는 `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`로, 네트워크에서 인증 없이 사용자 상호작용 없이 닿아 기밀성·무결성·가용성 모두에 높은 영향을 준다. 약점 분류는 CWE-73(외부에서 제어되는 파일 이름·경로)이다. **CVE 번호는 없다.**

영향받는 패키지는 Maven `nu.validator:validator`와 npm `vnu-jar`의 26.12.22 미만이다. 수정 버전은 26.12.22다. npm 레지스트리에 vnu-jar 26.12.22가 올라온 시각은 12월 22일 09시 44분(UTC)이고, GitHub의 latest 릴리스도 같은 날 12시 53분(UTC)에 갱신됐다. The Hacker News가 이 사건을 보도한 것은 12월 23일 02시 42분(KST)이다.

영향 범위에서 중요한 구분이 하나 있다. 권고가 지목한 것은 검증기를 **웹 서비스로 실행할 때**다. `nu.validator.servlet.Main`, `vnu.war`, Docker 이미지가 여기에 해당한다. 커맨드라인 검증기(`vnu`, `java -jar vnu.jar`)는 그 자체로는 영향받지 않는다. 하지만 신뢰할 수 없는 스키마 URL을 CLI나 `SimpleDocumentValidator`로 넘기는 서비스는 같은 방식으로 영향받는다는 단서가 붙는다.

W3C는 HTML 검증기를 내렸다. 함께 CSS Validator, Internationalization Checker, Feed validator, RDF Validator, Link Checker도 예방 차원에서 중단했다. HTML 검증기는 결함이 패치되고 서비스가 더 격리된 환경에서 돌 때까지 오프라인을 유지한다는 설명이다. 이 글을 쓰는 12월 23일 09시(KST) 현재 validator.w3.org/nu는 W3C 상태 페이지의 이번 인시던트 공지로 리다이렉트된다. 패치는 이미 나왔지만 W3C는 자체 서비스를 아직 올리지 않았다.

## 요청이 고르는 스키마, 시작할 때 미리 읽어 두는 스키마

Nu HTML Checker는 W3C가 GitHub에 공개한 Java 검증기다(`validator/validator`). HTML 문서를 받아 미리 정해진 스키마(HTML5 Relax NG 등)와 내장 검사기(ARIA, microdata, SVG 등)로 검사한다.

스키마를 고르는 방법은 두 가지다. 하나는 서버가 시작할 때 `resources/presets.txt`에서 읽는 **프리셋**이다. 이 파일에는 다섯 개 프리셋이 있고, 각 줄이 `HTML + SVG + MathML` 같은 라벨과 그 프리셋이 쓰는 스키마 URL 목록(예: `http://s.validator.nu/html5.rnc http://s.validator.nu/html5/assertions.sch http://c.validator.nu/all/`)을 담는다. 서버는 정적 초기화 단계에서 이 URL들의 스키마를 미리 읽어 `preloadedSchemaUrls`·`preloadedSchemas` 배열에 넣어 둔다. 조회는 이진 탐색이다.

다른 하나는 **요청이 직접 지정하는 스키마**다. 검증기 HTML 폼의 `schema` 입력 칸은 원래부터 `http(s)://…` URL이나 `data:…` URL 목록을 받도록 설계돼 있다. "내 문서를 내 스키마로 검사해 달라"는 기능이다. 문제는 이 기능을 서버가 어디까지 믿었는지다.

수정 전 `VerifierServletTransaction.java`의 `setup()`(1080행 부근)은 요청의 `preset` 파라미터가 비어 있지 않으면 그 값을, 아니면 `schema` 파라미터를 그대로 `schemaUrls`에 복사한다. 프리셋 목록과 대조하는 검사는 없다. 이어서 `validate()`가 `validatorByUrls(schemaUrls)`(1836행)를 부르고, 이 메서드는 값을 공백으로 쪼개 각 URL을 `validatorByUrl(url)` → `resolveSchema(url, jingPropertyMap)`(1925행)로 넘긴다.

```java
// VerifierServletTransaction.java (26.12.22 이전, resolveSchema)
int i = Arrays.binarySearch(preloadedSchemaUrls, url);
if (i > -1) {
    Schema rv = preloadedSchemas[i];
    if (options.contains(WrapProperty.ATTRIBUTE_OWNER)) {
        ...
    } else {
        return rv;
    }
}

externalSchema = true;

TypedInputSource schemaInput = (TypedInputSource) entityResolver.resolveEntity(null, url);
SchemaReader sr = null;
if ("application/relax-ng-compact-syntax".equals(schemaInput.getType())) {
    sr = CompactSchemaReader.getInstance();
} else {
    sr = new AutoSchemaReader();
}
Schema sch = sr.createSchema(schemaInput, options);
```

핵심은 `preloadedSchemaUrls`에서 못 찾은 URL을 **그대로 가져와 컴파일한다**는 점이다. 여기 쓰이는 `entityResolver`는 `LocalCacheEntityResolver`이고, 그 아래 `DataUriEntityResolver`와 `PrudentHttpEntityResolver`가 붙어 있다. `data:` URI와 `http(s)` URL을 모두 받아 읽는다. 마임 타입이 Relax NG Compact(`application/relax-ng-compact-syntax`)면 `CompactSchemaReader`, 아니면 `AutoSchemaReader`를 쓴다. `AutoSchemaReader`는 이름 그대로 스키마 문서를 보고 형식을 스스로 판별한다. 이 판별에 끼어 있는 것이 jing(빌드에서 `nu.validator.vendor.thaiopensource.*`로 리로케이트된 `thaiopensource` 라이브러리)의 **Schematron** 모듈이다. `jing-trang/mod/jing/mod.xml`에는 SchemaReaderFactory 제공자 두 개(`NewSaxonSchemaReaderFactory`, `SchematronSchemaReaderFactory`)가 등록돼 있었다.

Schematron(ISO/IEC 19757-3)은 XML 문서에 대한 규칙 기반 검증 언어다. jing의 Schematron 구현은 Schematron 스키마를 **XSLT 스타일시트로 컴파일**해서 JAXP `TransformerFactory`에 넘겨 실행한다. vnu.jar와 vnu.war에는 그 XSLT 엔진으로 **Saxon 9.1**(`jing-trang/lib/saxon9.jar`, 5,032,115바이트)이 함께 번들돼 있었다. `build/build.xml`이 이 jar를 jar와 war 양쪽에 압축해 넣는다. 문제는 Saxon 9.1이 **반사(reflexive) Java 확장 함수**를 허용한다는 것이다. Schematron 스키마 안의 XPath 식에서 `java.lang.Runtime.exec()` 같은 임의의 Java 메서드를 부를 수 있고, 같은 이유로 `unparsed-text()`는 검증기가 설치한 URI 리졸버를 거치지 않고 로컬 파일을 읽는다.

Saxon 판(edition)에 따라 위험도가 갈린다. Maven 아티팩트 `nu.validator:validator`의 POM이 선언하는 Saxon-HE 9.6.0-4는 반사 Java 호출을 거부하므로 이 경로에서는 Java 메서드 실행이 막힌다. 다만 `unparsed-text()`에 의한 로컬 파일 읽기는 그대로 가능하다. 반면 vnu.jar·vnu.war·npm `vnu-jar`·Docker 이미지에 번들된 Saxon 9.1, 그리고 Saxon-PE·Saxon-EE를 쓰는 빌드는 Java 호출까지 허용한다.

정리하면 이 결함은 **요청자가 보낸 '규칙 파일(데이터)'이 컴파일러를 거쳐 '코드'가 되고, 그 코드가 검증기 프로세스의 권한으로 실행되는** 구조다. CWE-73이 가리키는 지점과 같다. 검증기 자체는 Schematron을 한 번도 쓰지 않았다. 프리셋에 있는 `http://s.validator.nu/html5/assertions.sch`는 이름만 `.sch`일 뿐 Schematron 스키마가 아니라 내장 Assertions 검사기다. 쓰지 않는 기능이 인증 없는 요청 하나에 열려 있었고, 그 기능이 실행 엔진까지 데려왔다.

## 요청 하나에서 명령 실행까지

먼저 밝혀 둘 것이 있다. 공개된 PoC는 없다. W3C와 어드바이저리 어느 쪽도 공격자가 어떤 요청과 어떤 스키마 문서를 썼는지, `data:` URL을 썼는지 외부 URL을 썼는지 밝히지 않았다. 아래 흐름은 권고문과 26.12.22 이전 소스, 패치 diff를 맞춰 복원한 것이다.

1. 공격자는 인증 없이 검증기 서비스에 요청 하나를 보낸다. `schema` 또는 `preset` 파라미터에 Schematron 스키마를 가리킨다. 값은 공백으로 구분된 URL 목록이므로, 내장 스키마 URL 하나에 공격자 스키마 URL(또는 `data:` URL에 담은 Schematron 문서)을 섞어 넣을 수도 있다.
2. `setup()`이 파라미터 값을 프리셋 대조 없이 `schemaUrls`에 넣는다. `validatorByUrls()`가 공백으로 쪼개고, `resolveSchema()`는 이진 탐색에서 목록에 없는 URL을 확인하고 `externalSchema = true`로 표시한 뒤 엔티티 리졸버로 가져온다. `LocalCacheEntityResolver` → `DataUriEntityResolver` → `PrudentHttpEntityResolver` 사슬이 `data:` URL과 `http(s)` URL을 모두 처리한다.
3. `AutoSchemaReader`가 문서의 네임스페이스를 보고 Schematron을 고른다. `SchematronSchemaReaderFactory`가 `SchemaReaderImpl`을 만들고, 스키마는 XSLT로 컴파일된다. 실행 주체는 vnu.jar에 번들된 Saxon 9.1이다.
4. XSLT 평가 중 스키마의 XPath가 반사 Java 확장 함수로 `java.lang.Runtime.exec()` 같은 메서드를 호출한다. 명령은 검증기 프로세스가 도는 사용자 권한으로 실행된다. 같은 스키마에서 `unparsed-text()`로 그 사용자가 읽을 수 있는 로컬 파일을 읽어 갈 수도 있다.
5. W3C 네트워크에서 이 뒤에 벌어진 일은 보고서가 요약해 둔 그대로다. 검증기 서버에서 명령을 실행한 공격자는 32시간 동안 내부 시스템으로 이동하며 SSH 키와 시스템 암호를 주워 모았다. 설정·백업 시스템 자격증명이 그 안에 있었고, 다수 서버·설정 관리 시스템·소스코드 저장소 읽기로 이어졌다. 탐지는 20일, 자사가 만들지 않은 액세스 토큰 경보에서 시작됐다.

요청이 어떤 모양이었는지 파라미터 수준에서만 도식화하면 이렇다.

```text
# 요청 파라미터 (쿼리스트링 또는 multipart/form-data 본문)
# 값은 공백으로 구분된 스키마 URL 목록이다
preset=<스키마 URL 목록>
schema=http://s.validator.nu/html5.rnc data:application/xml,<Schematron 스키마 문서 …>

# setup() (수정 전)
String preset = request.getParameter("preset");
if (preset != null && !"".equals(preset)) {
    schemaUrls = preset;
} else {
    schemaUrls = request.getParameter("schema");
}
# → validatorByUrls() → SPACE.split(schemaList) → validatorByUrl(url) → resolveSchema(url, jingPropertyMap)
```

W3C 폼의 `schema` 입력 칸 자체가 예전부터 `https?://…` URL이나 `data:` URL 목록을 받도록 만들어져 있었다. 공격자는 취약점을 만들 필요도 없었다. 서비스가 본래 받던 입력의 한 갈래가 실행 가능한 스키마 형식이었을 뿐이다.

## 검증기를 돌리던 이가 지금 할 일

공개 인스턴스를 운영하거나 검증기를 내부 서비스로 돌리던 운영자가 지금 가장 먼저 할 일은 버전 확인과 업그레이드다. 26.12.22 이상이면 이번 경로는 닫힌다.

```bash
# npm 배포판
npm ls vnu-jar          # 26.12.22 이상인지 확인

# vnu.jar / vnu.war 에 Saxon이 아직 들어 있는지 (수정 전 빌드의 특징)
unzip -l vnu.jar | grep -i saxon9.jar
unzip -l vnu.war | grep -i saxon9.jar
```

이미 패치 전 버전을 인터넷이나 신뢰할 수 없는 클라이언트에 열어 두었다면, 권고는 그 서버를 **이미 침해됐을 가능성이 있는 것으로 취급**하라고 말한다. 접근 로그에서 `schema`·`preset` 값 가운데 프리셋 파일에 없는 값을 찾고, 검증기 사용자 계정이 읽을 수 있었던 자격증명을 전부 회전한다. 다만 검증기 폼은 두 파라미터를 `multipart/form-data` 필드로 POST하기 때문에 대부분의 접근 로그에는 POST 본문이 남지 않는다. 로그에 깨끗하다고 해서 공격이 없었다고 단정할 수 없다는 것이 권고의 단서다. 검증기는 설계상 임의 URL을 가져오므로, 검증기 프로세스가 내부 서비스에 닿지 못하게 분리하는 것도 함께 권고된다.

당장 올릴 수 없다면 두 가지 중 하나다. 신뢰할 수 없는 클라이언트에 서비스를 노출하지 않거나, 앞단 리버스 프록시에서 `schema`·`preset` 파라미터가 비어 있지 않으면서 프리셋 파일의 값과 **정확히 일치하지 않는** 요청을 전부 거절한다. 이 필터는 쿼리스트링뿐 아니라 POST 본문(multipart 폼 필드)까지 봐야 한다.

검증기 서비스가 아니라 CLI만 쓴다면 이번 결함 자체로는 영향이 없다. 다만 사용자 입력을 스키마 URL로 받아 CLI에 넘기는 래퍼가 있다면 같은 취급을 해야 한다. 또 26.12.22의 수정은 부수 효과로 CLI의 `--schema` 옵션에서 Schematron 스키마 지원을 없앴다. Schematron 스키마로 CLI 검증을 하던 파이프라인은 빌드가 깨지거나 조용히 다르게 동작할 수 있으니, 업그레이드 전에 확인하는 것이 좋다.

## 패치: 진입로와 실행 능력을 함께 걷어냈다

수정은 12월 20일, 그러니까 W3C가 침입을 탐지한 날과 같은 날 UTC 12시 30~50분에 커밋 세 개로 들어갔다. 26.12.22 릴리스는 이 셋을 묶는다.

| 커밋 | 바뀐 파일 | 내용 |
| :--- | :--- | :--- |
| `cf8fa88` (12:30:16 UTC) | `src/nu/validator/servlet/VerifierServletTransaction.java` (+46/−80) | `resolveSchema()`가 시작 시 미리 읽은 스키마만 반환. 요청 URL 스키마는 "Only built-in schemas are supported." 오류로 거부하고 `CannotFindPresetSchemaException`. `externalSchema`·`externalSchematron` 플래그와 관련 통계 제거 |
| `d604c23` (12:30:56 UTC) | `jing-trang/mod/jing/mod.xml` (+0/−3) | 번들 jing에서 `schematron` 모듈 의존과 `NewSaxonSchemaReaderFactory`·`SchematronSchemaReaderFactory` 제공자 등록 제거. vnu CLI의 `--schema`도 Schematron을 받지 않게 됨 |
| `f180e4c` (12:50:05 UTC) | `build/build.py`, `build/build.xml`, `CREDITS`, `README.md` | `saxon9.jar`를 jar·war·클래스패스에서 제거, POM의 `net.sf.saxon:Saxon-HE:9.6.0-4` 의존 제거, CREDITS의 Saxon 라이선스 381줄 제거 |

첫 번째 커밋이 연 코드의 핵심은 이렇다.

```java
// 26.12.22 (cf8fa88) — resolveSchema()
int i = Arrays.binarySearch(preloadedSchemaUrls, url);
if (i > -1) {
    Schema rv = preloadedSchemas[i];
    if (!options.contains(WrapProperty.ATTRIBUTE_OWNER)) {
        return rv;
    }
    if (rv instanceof CheckerSchema) {
        errorHandler.error(new SAXParseException(
                "A non-schema checker cannot be used as an attribute schema.",
                null, url, -1, -1));
        throw new IncorrectSchemaException();
    }
}
// A schema from a request-supplied URL is never loaded: Compiling one can run arbitrary code.
errorHandler.schemaError(new SAXException("Only built-in schemas are supported."));
throw new CannotFindPresetSchemaException();
```

패치의 성격을 한 줄로 줄이면 이렇다. **입구를 막고(요청 URL 스키마 조회·컴파일 제거), 능력을 걷어냈다(Schematron 지원과 Saxon 제거).** `resolveSchema()`는 이제 프리셋 파일과 내장 검사기에서 미리 읽어 둔 URL만 반환한다. `schema`·`preset` 파라미터는 폼이 쓰는 프리셋 URL 목록은 계속 받되 그 외는 받지 않는다. `d604c23`의 커밋 메시지는 번들 jing에서 Schematron을 빼도 검증기 안에서 그 기능을 쓰는 곳이 없었다고 적는다. `assertions.sch`라는 이름의 URL은 내장 Assertions 검사기이고 Schematron 스키마가 아니었다. `f180e4c`는 그 Schematron 지원만을 위해 jar·war에 들어 있던 Saxon 9.1과 Maven 의존성(Saxon-HE 9.6.0-4)까지 전부 걷어냈다. XSLT 프로세서가 필요 없어진 이상 남길 이유가 없었다.

> 권고는 수정 버전을 26.12.22로 명시한다. npm `vnu-jar`, GitHub latest 릴리스(vnu.jar·vnu.war), Docker 이미지 가운데 쓰는 배포판을 26.12.22 이상으로 올리면 된다. W3C 자신은 패치와 별개로 인터넷에서 콘텐츠를 처리하는 서비스를 내부망에서 격리하고, 백업·설정 관리 시스템을 강화하고, 시크릿을 전용 시크릿 매니저로 옮기고, 비정상 활동을 분 단위로 잡는 경보를 붙이겠다고 밝혔다. 데이터베이스 비밀번호부터 TLS 인증서까지 모든 자격증명 교체와 서버 재구축도 진행 중이다.

W3C 계정이 있는 사람에게 W3C가 요구한 조치는 계정 비밀번호 변경(전체 초기화 완료)과 재사용 중인 다른 서비스의 같은 비밀번호 변경이다. 또 W3C를 사칭해 은행 계좌 변경이나 급한 송금을 요구하는 메일은 평소 믿는 다른 경로로 확인하고, 실제 대화를 인용하는 피싱 메일에 유의하라고 당부했다. W3C는 이메일로 비밀번호를 묻지 않는다.

## 확인되지 않은 것들

- CVE 번호는 부여되지 않았다. GitHub 보안 권고와 벤더 권고만 있다. 취약점 스캐너가 CVE 기준으로는 잡지 못할 수 있다.
- 공개 PoC와 침해 지표는 없다. 공격자가 어떤 엔드포인트에 어떤 스키마 문서를 보냈는지, `data:` URL을 썼는지 외부 URL을 썼는지 어느 쪽도 밝혀지지 않았다. 이 글의 공격 흐름은 권고문과 소스 diff에서 복원한 것이다.
- W3C는 영향받은 계정·메일함·기록의 규모와 공격자를 아직 밝히지 않았다. 조사가 끝나면 더 자세한 보고서를 내겠다고만 적었다.
- W3C 계정 자격증명의 해시 방식과 저장 구조는 공개되지 않았다. 해시는 오프라인에서 공격할 수 있다는 W3C의 표현 외에 실제 크래킹 난이도는 알 수 없다.
- W3C 외 다른 운영자의 공개 검증기 인스턴스가 실제로 악용됐는지는 알려지지 않았다.
- 이 글은 PoC를 직접 만들어 실행해 재현하지 않았다. 조회 경로와 패치 diff, 권고문 서술로 확인한 내용만 적었다.

*참고 자료: [W3C Blog — Security incident of 19–20 December 2026](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/) · [GitHub Advisory — GHSA-h42g-x9f9-rgvr](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr) · [validator/validator 커밋 cf8fa88](https://github.com/validator/validator/commit/cf8fa88594121556003c3cd852aab6e014b925c1) · [커밋 d604c23](https://github.com/validator/validator/commit/d604c23c94a5430b094d41c2497657cb58ce3671) · [커밋 f180e4c](https://github.com/validator/validator/commit/f180e4c48fecf49e4d19f5d87a5f93d16fc4abba) · [W3C Status — 이번 인시던트 공지](https://status.w3.org/incidents/rldclvrkyfxb) · [The Hacker News — Hacker Breaches W3C via Critical HTML Validator Flaw, Steals Account Password Hashes](https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html) · [validator/validator — 26.12.22 이전 소스(9980b10)](https://github.com/validator/validator/tree/9980b10ee70ee823d7a36facd08364831884396d) · [validator/validator — resources/presets.txt](https://github.com/validator/validator/blob/9980b10ee70ee823d7a36facd08364831884396d/resources/presets.txt)*
