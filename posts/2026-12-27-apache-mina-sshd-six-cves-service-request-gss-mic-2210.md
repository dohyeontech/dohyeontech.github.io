---
title: "[취약점 분석] Apache MINA SSHD 6건 CVE — 서비스 재요청으로 로그인 실패 한도가 초기화되고, 캐시 인증기에서는 다른 사용자 이름으로 인증된다 (2.21.0 수정)"
seo_title: "Apache MINA SSHD 6건 CVE — 서비스 재요청·타 사용자 인증, 2.21.0 수정"
slug: apache-mina-sshd-six-cves-service-request-gss-mic-2210
date: "2026-12-27"
time: "09:00"
category: "취약점 분석"
tags: ["Apache MINA SSHD", "CVE-2026-145781", "CVE-2026-113878", "CVE-2026-133125", "SSH_MSG_SERVICE_REQUEST", "gssapi-with-mic", "CachingPublicKeyAuthenticator", "Pre-auth DoS", "Java SSH", "2.21.0"]
thumbnail: /assets/images/thumb_mina_sshd_six_cves.png
summary: "12월 26일 Apache MINA SSHD 2.21.0 릴리스 노트와 oss-security에 6건의 CVE가 공개됐다(2.21.0·3.0.0-M8 수정). 가장 무거운 CVE-2026-145781(CVSS 8.1)은 서버가 이미 실행 중인 ssh-userauth 서비스에 대한 SSH_MSG_SERVICE_REQUEST를 다시 받아들이는 결함이다. 2.20.1의 startService()는 요청마다 새 ServerUserAuthService를 만들어 세션 단위 로그인 실패 한도(max-auth-requests, 기본 20)를 0으로 되돌린다. 세션에 붙는 CachingPublicKeyAuthenticator 캐시가 키만으로 색인되면 자기 키로 다른 사용자 이름으로 인증할 수 있다고 권고는 적는다. CVE-2026-113878(8.1)은 서버 측 gssapi-with-mic의 MIC 검사를 건너뛰고, CVE-2026-133125(7.5)는 인증 전 OOM이다. 수정 커밋 e06df7c1db·906a367e8d·e8d5385eb3 등의 diff와 2.20.1 소스 라인으로 원인을 정리했다. 12월 27일 09시 현재 악용 보고·KEV 등재·CVE.org 레코드 공개는 없다."
author: "김도현"
cover: /assets/images/thumb_mina_sshd_six_cves.png
---

## 형식만 맞는 요청 하나가 세션의 로그인 제한을 지운다

12월 26일 15시 33분(UTC, 한국 시각 12월 27일 00시 33분), Apache MINA 프로젝트의 Thomas Wolf가 oss-security에 6건의 CVE 공지를 연달아 올렸다(oss-sec q4/1343~1348, 15:33:26~15:34:48 UTC). 같은 시각 Apache MINA SSHD 2.21.0 릴리스 페이지의 "Security Fixes" 절에도 6건이 모두 "announced 2026-12-26"으로 올라 있다. Apache MINA SSHD는 Java 애플리케이션 안에 넣어 SSH 서버나 클라이언트를 만드는 라이브러리다(`sshd-core`·`sshd-sftp`·`sshd-scp`). 수정본은 2.x 라인의 **2.21.0**과 3.0 개발 라인의 **3.0.0-M8**이다. 권고가 적은 영향 범위는 2.x에서 2.21.0 미만(항목별 하한은 0.6.0·1.0.0·2.5.0), 3.0은 3.0.0-M1부터 3.0.0-M7까지다.

| CVE | CVSS 3.1 | 무엇인가 |
| :--- | :--- | :--- |
| CVE-2026-145781 | 8.1 High | 서버가 이미 실행 중인 `ssh-userauth`에 대한 `SSH_MSG_SERVICE_REQUEST`를 다시 받아들인다 → 실패 횟수 초기화, `CachingPublicKeyAuthenticator` 사용 시 다른 사용자 이름으로 인증 |
| CVE-2026-113878 | 8.1 High | 서버 측 `gssapi-with-mic` 인증에서 MIC 검사 우회 |
| CVE-2026-133125 | 7.5 High | 인증 전(pre-auth) OOM |
| CVE-2026-124322 | 6.5 Medium | WinSCP용 제한 셸(SCP)이 개행 없는 명령을 무한 버퍼링 → 서버 메모리 고갈 |
| CVE-2026-120321 | 6.5 Medium | SFTP 오류 경로의 파일 핸들 누수 → OS 파일 핸들 고갈 |
| CVE-2026-147699 | 5.9 Medium | 클라이언트가 첫 키 교환이 끝나기 전에 받은 데이터를 서비스·채널 데이터로 처리 |

제보자는 CVE-2026-145781가 Özgün Kültekin(wakefield.co), F1Security Team HLML(@HLMLSAMDO), Vontee of Asiainfo-sec, 113878이 MUTED CYBERSECURITY S.L.과 Vontee of Asiainfo-sec, 133125가 Dickson Wu(SEAL & CertiK)와 Vontee of Asiainfo-sec, 124322가 Alex Palinkash와 Vontee of Asiainfo-sec, 120321이 Wanxin Yin(MegaVector / yaklang.io), 147699가 Fabian Bäumer(Ruhr University Bochum)다.

무게는 앞의 세 건에 있다. CVE-2026-145781은 로그인 전에 보내는 서비스 요청 하나로 세션 단위 인증 시도 한도를 0으로 되돌린다. Apache SSHD의 기본 한도는 `max-auth-requests` 20회다. 한 TCP 연결에서 20번씩 잘라 비밀번호를 계속 넣을 수 있게 되고, 서버가 `CachingPublicKeyAuthenticator`로 공개키 판정을 감싸 두었다면 "자기 키로 다른 사용자의 이름으로 인증"까지 가능하다고 권고가 직접 적는다. CVE-2026-113878은 Kerberos SSO 환경에서 MIC 검증이 빠진다. CVE-2026-133125는 계정 없이, 키 교환 전에, 연결 하나로 서버 JVM을 OOM으로 몰 수 있다(`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H`).

영향 면적을 가르는 조건 두 가지는 코드에서 확인된다. 서버 측 `gssapi-with-mic`는 기본 인증 팩토리 목록에 자동으로 들어가지 않는다. `ServerAuthenticationManager.resolveUserAuthFactories()`는 `manager.getGSSAuthenticator() != null`일 때만 GSS 팩토리를 추가한다(`ServerAuthenticationManager.java:183-185`, 2.20.1). 또 `CachingPublicKeyAuthenticator`는 2.20.1 배포 소스 전체에서 이 클래스를 직접 인스턴스화하는 다른 코드가 없다. 애플리케이션이 명시적으로 감싸야 쓰인다. 반대로 pre-auth OOM과 서비스 재요청은 기본 설정 그대로의 서버에 닿는다. SCP 셸은 서버가 shell factory로 `ScpCommandFactory`를 쓰는 구성에서 열리고, 그 경우 `scp-enable-scp-shell`이 기본 `true`다(`ScpModuleProperties.java:75-76`).

12월 27일 09시(KST) 현재 공개 악용 보고, 동작하는 PoC, CISA KEV 등재는 모두 없다. CISA KEV 카탈로그는 `2026.12.23`판 1,867건 그대로다. CVE.org 레코드는 아직 `RESERVED`이고(cveawg API가 404 `CVE_RECORD_DNE`), NVD 조회도 0건, GitHub Advisory DB에도 `org.apache.sshd:sshd-core`의 새 항목이 없다(2021~2023년 3건뿐). Dependabot 같은 의존성 경보가 뜨기 전에 수동으로 버전을 확인해야 하는 상태다.

공개 시점에도 눈에 띄는 간격이 있다. 2.21.0과 3.0.0-M8 아티팩트는 12월 17일에 먼저 올라갔다. GitHub 릴리스 공개 시각은 2026-12-17 14:22:24 UTC(23:22 KST)이고, Maven Central의 `sshd-core` 메타데이터 `lastUpdated`는 2026-12-17 11:59:30 UTC다. 보안 공지는 아흐레 뒤인 12월 26일에 나왔다. 그 사이 의존성 해석기는 2.21.0을 평범한 새 버전으로 받아올 수 있었지만 취약점은 알려지지 않았다. 프로젝트가 이 간격을 설명한 자료는 없다.

| 시각 (KST) | 사건 |
| :--- | :--- |
| 2026-10-29 06:33 | 2.20.1·3.0.0-M7 GitHub 릴리스 게시 — 직전 버전 |
| 2026-11-15 20:55 | `906a367e8d` Fix server-side GSS auth · `77f1aa0164` Fix file handle leak · `39a51bd87c` ScpShell: limit command line length |
| 2026-11-20 01:47 | `e8d5385eb3` Improve SessionHelper.doReadIdentification() |
| 2026-12-07 00:11 | `e06df7c1db` Tighten service requests |
| 2026-12-11 06:42 | `571890deb5` [server] Fail early on unknown service name |
| 2026-12-12 07:42 | `abe46877ff` Fix state machine · `f7ab5565be` UserAuthService accepts only authentication messages |
| 2026-12-13 22:35 | `b8de1e415a` [maven-release-plugin] prepare release sshd-2.21.0 |
| 2026-12-17 20:59 | Maven Central에 2.21.0·3.0.0-M8 게시 (metadata lastUpdated 11:59:30 UTC) |
| 2026-12-17 23:22 | GitHub 릴리스 2.21.0·3.0.0-M8 게시 |
| 2026-12-27 00:33~00:34 | oss-security 6건 공지(q4/1343~1348), 2.21.0 릴리스 노트 Security Fixes 공개 |
| 2026-12-27 02:39~02:44 | 2차 보도 시작 (Rescana 17:39 UTC, Radixical 17:44 UTC) |
| 2026-12-27 09:00 | 작성 시점: CVE.org RESERVED, NVD 0건, GitHub Advisory DB 미등재, CISA KEV 변동 없음 |

## SSH의 서비스 요청은 자격 증명이 아니라 상태 전이인데, 2.20.1은 상태를 기억하지 않았다

RFC 4253 10절의 SSH는 전송 계층(키 교환·암호화)과 서비스 계층을 나눈다. 키 교환이 끝나면 클라이언트가 서비스 이름을 담은 `SSH_MSG_SERVICE_REQUEST`(5)를 보내고, 서버는 `SSH_MSG_SERVICE_ACCEPT`(6)로 답한 뒤 그 서비스 안에서 다음 메시지를 처리한다. 인증은 `ssh-userauth` 서비스(USERAUTH_REQUEST 50, USERAUTH_SUCCESS 52), 인증 뒤의 채널은 `ssh-connection` 서비스다. 2차 보도(Brandefense)는 이걸 "서비스 요청은 비밀번호나 공개키 시도가 아니라 상태 전이"라고 요약한다. 상태 전이가 상태를 보존하지 않으면, 같은 이름을 몇 번이고 다시 요청하는 것만으로 그 서비스 안의 카운터가 새로 시작된다.

### 1) startService는 같은 서비스라도 새로 만든다 — CVE-2026-145781

2.20.1의 `AbstractServerSession.startService()`는 이름으로 팩토리를 찾아 매번 새 서비스 객체를 만든다. 지금 실행 중인 서비스와 같은 이름인지 비교하는 줄이 없다.

```java
// sshd-core/src/main/java/org/apache/sshd/server/session/AbstractServerSession.java:259-264, 290 (2.20.1)
public void startService(String name, Buffer buffer) throws Exception {
    ValidateUtils.checkNotNullAndNotEmpty(name, "No service name specified");
    FactoryManager factoryManager = getFactoryManager();
    ServiceFactory factory = NamedResource.findByName(name, String.CASE_INSENSITIVE_ORDER,
            factoryManager.getServiceFactories());
    Service service = factory == null ? null : factory.create(this);
    ...
    currentService.set(service, factory.getName(), true);
}
```

이 함수는 `AbstractSession.handleServiceRequest()`(850-880행)가 부른다. KEX 상태만 확인한 뒤 `startService`에 넘기고, 곧바로 `SSH_MSG_SERVICE_ACCEPT`를 써서 돌려준다(875-878행). `CurrentService.set()`은 `currentName`·`currentService`를 새 객체로 덮어쓰고 새 서비스의 `start()`를 부른다(`CurrentService.java:77-87`). 이전 서비스 객체를 닫는 코드는 없다.

인증 서비스의 카운터는 그 객체의 인스턴스 필드다.

```java
// sshd-core/src/main/java/org/apache/sshd/server/session/ServerUserAuthService.java:83-84, 95, 260-283 (2.20.1)
private int maxAuthRequests;
private int nbAuthRequests;
...
maxAuthRequests = CoreModuleProperties.MAX_AUTH_REQUESTS.getRequired(this); // 기본 20
...
if ((this.authUserName == null) || (this.authService == null)) {
    this.authUserName = username;
    this.authService = service;
} else if (this.authUserName.equals(username) && this.authService.equals(service)) {
    nbAuthRequests++;
    if (nbAuthRequests > maxAuthRequests) {
        ...
        if (disconnectSession) {
            session.disconnect(SshConstants.SSH2_DISCONNECT_NO_MORE_AUTH_METHODS_AVAILABLE,
                    "Too many authentication failures: " + nbAuthRequests);
            return false;
        }
    }
}
```

`max-auth-requests`의 기본값은 20이다(`CoreModuleProperties.java:584-585`). `SSH_MSG_SERVICE_REQUEST "ssh-userauth"`가 다시 들어오면 `factory.create(this)`가 새 `ServerUserAuthService`를 만들고 `nbAuthRequests`는 0, 첫 인증 요청에서 묶이는 `authUserName`·`authService`도 `null`로 돌아간다. 생성자는 `s.resetAuthTimeout()`도 다시 부른다(131행). 세션에 걸어 둔 인증 타임아웃까지 새로 시작된다. 다만 이미 인증이 끝난 세션에서는 새 서비스 생성자가 `Session already authenticated`로 거절하므로(90-92행), 이 재요청은 권고가 적은 대로 "인증이 아직 끝나지 않았을 때"만 통한다.

### 2) 세션에 붙는 공개키 캐시는 서비스보다 오래 산다 — CachingPublicKeyAuthenticator

권고의 후반부, "자기 키로 다른 사용자 이름으로 인증"은 별도의 캐시 클래스에서 나온다. 2.20.1의 `CachingPublicKeyAuthenticator`는 판정 결과를 **세션** 속성에 `Map<PublicKey, Boolean>`으로 저장한다. 키는 공개키 하나뿐이고 사용자 이름은 맵의 키에 들어가지 않는다.

```java
// sshd-core/src/main/java/org/apache/sshd/server/auth/pubkey/CachingPublicKeyAuthenticator.java:44-45, 54-56, 70-72, 83-85 (2.20.1)
public static final AttributeRepository.AttributeKey<Map<PublicKey, Boolean>> CACHE_ATTRIBUTE
        = new AttributeRepository.AttributeKey<>();
...
public boolean authenticate(String username, PublicKey key, ServerSession session) {
    Map<PublicKey, Boolean> map = resolveCachedResults(username, key, session);
    Boolean result = map.get(key);
    if (result == null) {
        ...
        result = authenticator.authenticate(username, key, session);
        ...
        if (!(key instanceof OpenSshCertificate)) {
            map.put(key, result);
        }
...
protected Map<PublicKey, Boolean> resolveCachedResults(String username, PublicKey key, ServerSession session) {
    return session.computeAttributeIfAbsent(CACHE_ATTRIBUTE, attr -> new ConcurrentHashMap<>());
}
```

캐시가 `ServerSession`의 속성에 붙어 있으므로, `ssh-userauth` 서비스를 새로 만들어도 캐시는 그대로 남는다. 위임 인증기(delegate)가 한 사용자 이름에 대해 `true`를 돌려줬다면, 그 결과는 같은 키를 쓰는 다른 사용자 이름의 질의에도 그대로 반환된다. 권고는 "클라이언트가 일련의 이벤트 순서를 강제해 결국 자기 키로 다른 사용자의 이름으로 인증에 성공할 수 있다"고만 적고 순서는 밝히지 않는다. 위의 두 성질 — 서비스 재요청으로 새 인증 서비스가 만들어지고, 세션 수준의 긍정 캐시가 사용자 이름을 구분하지 않는다 — 이 그 순서를 가능하게 하는 재료라는 것이 코드를 읽은 결론이다. 권고가 단계별 절차를 확인해 준 것은 아니다.

### 3) 토큰이 없으면 MIC를 기다리지 않고 성공을 돌려준다 — CVE-2026-113878

RFC 4462의 `gssapi-with-mic`는 GSS 컨텍스트가 선 뒤 클라이언트가 세션 ID와 인증 요청을 묶은 MIC(메시지 무결성 코드, `SSH_MSG_USERAUTH_GSSAPI_MIC`=66)를 보내고 서버가 검증하는 방식이다. 2.20.1의 `UserAuthGSS.doAuth()`는 컨텍스트가 막 서고 보낼 토큰이 없을 때 MIC를 기다리지 않고 `true`를 반환한다.

```java
// sshd-core/src/main/java/org/apache/sshd/server/auth/gss/UserAuthGSS.java:163-190 (2.20.1)
} else {
    // Not established - new token to process
    byte[] tok = buffer.getBytes();
    byte[] out = context.acceptSecContext(tok, 0, tok.length);
    boolean established = context.isEstablished();
    ...
    // Send return token if necessary
    if (NumberUtils.length(out) > 0) {
        Buffer b = session.createBuffer(SshConstants.SSH_MSG_USERAUTH_INFO_RESPONSE, out.length + Integer.SIZE);
        b.putBytes(out);
        session.writePacket(b);
        return null;
    } else {
        return established;
    }
}
```

`out`이 비어 있지 않으면 토큰을 보내고 `null`(메시지 더 필요)을 반환하지만, 비어 있으면 `established`를 그대로 반환한다. 인증 프레임워크에 `true`는 "이 방식으로 인증 성공"을 뜻한다. 134-162행의 MIC 검증(`context.verifyMIC(...)`)은 컨텍스트가 선 뒤 다음 메시지가 들어왔을 때만 실행되는데, 그 메시지를 받기 전에 이미 성공이 선언되는 것이다.

수정 커밋 `906a367e8d`는 이 흐름을 `createContext()`와 `verifyMic()`로 나눈다. 컨텍스트가 서면 `context.getIntegState()`로 무결성 보호가 켜져 있는지 확인해 아니면 `Boolean.FALSE`를 돌려주고(RFC 4462 3.4절), 토큰 유무와 상관없이 `null`을 반환해 다음 메시지를 기다린 뒤 `SSH_MSG_USERAUTH_GSSAPI_MIC`가 아니면 프로토콜 오류로 끊는다. 같은 커밋은 `AbstractConnectionService.process()`에 "명령 번호가 `SSH_MSG_GLOBAL_REQUEST`(80)보다 작으면 프로토콜 오류"라는 방어선도 넣었다. 커밋 메시지는 "올바른 클라이언트라면 보냈을 MIC(66) 메시지가 연결 서비스로 흘러들어 왔을 것"이라고 적는다.

### 4) CR 바이트는 줄 길이 검사를 지나가지 않는다 — CVE-2026-133125

권고는 "악성 클라이언트가 유발하는 sshd-core의 결함으로 인증 전 OOM"이라고만 적는다. 2.20.1의 `SessionHelper.doReadIdentification()`를 보면 그 자리가 보인다. 식별 문자열을 읽는 루프가 캐리지 리턴(`\r`)을 만나면 `needLf`만 세우고 `continue`한다. 줄 길이 검사는 `data`에 실제로 쌓인 바이트 수(`pos`)만 본다.

```java
// sshd-core/src/main/java/org/apache/sshd/common/session/helpers/SessionHelper.java:875-918 (2.20.1)
for (byte[] data = new byte[SessionContext.MAX_VERSION_LINE_LENGTH];;) {
    int pos = 0; // start accumulating line from scratch
    for (boolean needLf = false;;) {
        if (buffer.available() == 0) {
            // Need more data, so undo reading and return null
            buffer.rpos(rpos);
            return null;
        }
        byte b = buffer.getByte();
        ...
        if (b == '\r') {
            needLf = true;
            continue;
        }
        if (b == '\n') {
            break;
        }
        if (needLf) { throw new StreamCorruptedException("Incorrect identification (bad line ending) ..."); }
        if (pos >= data.length) { throw new StreamCorruptedException("Incorrect identification (line too long) ..."); }
        data[pos++] = b;
    }
```

`\r`은 `pos`를 늘리지 않고 루프를 계속 돌기 때문에, `\r`만 보내면 256바이트 줄 제한(`SessionContext.MAX_VERSION_LINE_LENGTH`=256, `SessionContext.java:74`)에 걸리지 않는다. 개행이 끝내 오지 않으면 878-881행이 읽기 위치를 되돌리고 `null`을 반환한다. 호출자인 `AbstractSession.messageReceived()`는 소켓에서 받은 데이터를 `decoderBuffer.putBuffer(buffer)`로 덧붙인 뒤 `readIdentification()`이 `false`면 `compact()` 없이 그대로 반환한다(`AbstractSession.java:508-521`). 들어오는 대로 버퍼가 자란다. 서버 경로에는 상한이 없다. `maxIdentSize` 검사(937-939행)는 `server || str.startsWith("SSH-")`로 반환하는 933-935행 뒤에 있어서, 서버가 닿지 않는 위치다. `\r`을 끊임없이 보내면 `decoderBuffer`가 힙 상한까지 커진다.

수정 커밋 `e8d5385eb3`은 이 함수를 바이트 스캔으로 다시 쓴다.

```java
// 수정 커밋 e8d5385eb3, SessionHelper.doReadIdentification() (2.21.0)
if (expectLf && uByte != '\n') {
    throw new StreamCorruptedException("CR not followed by LF");
}
...
case '\r':
    expectLf = true;
    break;
...
if (i - current + 1 >= maxIdentSize) {
    String msg = "No identification received in " + maxIdentSize + " bytes";
    ...
    throw new StreamCorruptedException(msg);
}
```

`\r` 뒤에는 반드시 `\n`이 와야 하고, 개행이 없어도 식별 문자열 전체가 `max-identification-size`(기본 16×1024, `CoreModuleProperties.java:471-472`)를 넘으면 끊는다. 서버는 첫 4바이트가 `SSH-`가 아니면 즉시 거절한다. 식별 줄 길이 제한은 RFC 4253 4.2절대로 식별 줄에만 적용하고(댓글의 UTF-8 4바이트 문자를 감안), preamble 줄은 클라이언트만 받는다.

### 5) WinSCP 제한 셸의 무한 readLine — CVE-2026-124322

`ScpCommandFactory`는 shell 요청을 받을 때 클라이언트의 SSH 식별 문자열에 `WinSCP`가 들어 있으면 자체 제한 셸을 돌려준다. 여기서 `clientVersion`은 클라이언트가 접속 첫머리에 보내는 식별 문자열이라, 인증한 클라이언트가 스스로 WinSCP라고 밝히면 그 경로를 탄다.

```java
// sshd-scp/src/main/java/org/apache/sshd/scp/server/ScpCommandFactory.java:250-256, 269 (2.20.1)
public ShellFactory selectShellFactory(ChannelSession channelSession) throws IOException {
    SessionContext session = channelSession.getSessionContext();
    String clientVersion = session.getClientVersion();
    // SSHD-1009 + SSHD-1283
    if (ScpModuleProperties.ENABLE_SCP_SHELL.getRequired(channelSession) && clientVersion.contains("WinSCP")) {
        return this;
    }
    return delegateShellFactory;
}
...
return new ScpShell(channel, resolveExecutorService(), ...);
```

`ScpShell.readLine()`은 개행이 올 때까지 읽은 글자를 길이 제한 없이 `StringBuilder`에 쌓는다.

```java
// sshd-scp/src/main/java/org/apache/sshd/scp/server/ScpShell.java:272-280 (2.20.1)
protected String readLine(Reader reader) throws IOException {
    StringBuilder sb = new StringBuilder();
    while (true) {
        int c = reader.read();
        if ((c < 0) || c == '\n') {
            break;
        }
        sb.append((char) c);
    }
```

개행을 보내지 않으면 셸 세션 하나가 서버 Java 프로세스의 힙을 끝까지 채울 수 있다. 권고는 "성공한 클라이언트가 개행을 보내지 않는 것만으로 서버 측 메모리를 고갈시킬 수 있다"고 쓴다. 영향 범위는 2.5.0~2.20.1과 3.0.0-M1~M7이고, CVSS 벡터는 `AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N/A:H`다.

### 6) SFTP 오류 경로에서 열린 채 남는 채널 — CVE-2026-120321

`FileHandle` 생성자는 파일을 열 때 속성 지정이 지원되지 않으면(`UnsupportedOperationException`) 속성 없이 다시 연다. 그다음 `subsystem.doSetAttributes(...)`를 try 블록 **밖에서** 부른다.

```java
// sshd-sftp/src/main/java/org/apache/sshd/sftp/server/FileHandle.java:86-103 (2.20.1)
SftpFileSystemAccessor accessor = subsystem.getFileSystemAccessor();
SeekableByteChannel channel;
try {
    channel = accessor.openFile(
            subsystem, this, file, handle, openOptions, fileAttrs);
} catch (UnsupportedOperationException e) {
    channel = accessor.openFile(
            subsystem, this, file, handle, openOptions, IoUtils.EMPTY_FILE_ATTRIBUTES);
    subsystem.doSetAttributes(SftpConstants.SSH_FXP_OPEN, "", file, attrs, false);
}
this.fileChannel = channel;

try {
    signalHandleOpen();
} catch (IOException e) {
    close();
    throw e;
}
```

94행 `doSetAttributes`가 예외를 던지면 방금 연 `channel`은 `this.fileChannel`에 대입되기 전이라 `close()`로도 닫히지 않는다. `DirectoryHandle`도 같은 모양이다. `fileList = ds.iterator();`(64행)가 try 블록(66행) 밖에 있어, `iterator()`가 던지면 열린 `DirectoryStream`이 그대로 남는다. 인증된 SFTP 클라이언트가 이 오류 경로를 반복해 OS 파일 핸들을 고갈시킬 수 있다. 권고는 오류 경로의 핸들 누수와 "서버 Java 프로세스의 OS 파일 핸들 고갈"만 기술하며, 어떤 파일시스템·요청 조합에서 `doSetAttributes`가 실패하는지는 적지 않는다.

### 7) 첫 키 교환이 끝나기 전에 온 메시지가 서비스로 흘러간다 — CVE-2026-147699

`AbstractSession.doHandleMessage()`는 `SSH_MSG_SERVICE_REQUEST`·`SERVICE_ACCEPT`·`EXT_INFO`·`NEWCOMPRESS`를 받으면 `failStrictKex(cmd)`를 부르고 처리한다. 이 가드는 strict KEX를 **협상한 경우에만** 예외를 던진다. 그 밖의 명령은 기본 분기에서 `currentService.process(cmd, buffer)`로 넘어간다.

```java
// sshd-core/src/main/java/org/apache/sshd/common/session/helpers/AbstractSession.java:605-608, 640-644, 662-667 (2.20.1)
case SshConstants.SSH_MSG_SERVICE_REQUEST:
    failStrictKex(cmd);
    handleServiceRequest(buffer);
    break;
...
} else {
    failStrictKex(cmd);
    if (currentService.process(cmd, buffer)) {
        resetIdleTimeout();
    }
...
protected void failStrictKex(int cmd) throws SshException {
    if (!initialKexDone && strictKex) {
        throw new SshException(SshConstants.SSH2_DISCONNECT_KEY_EXCHANGE_FAILED,
                SshConstants.getCommandMessageName(cmd) + " not allowed during initial key exchange in strict KEX");
    }
}
```

2.20.1은 첫 KEX 제안에 strict KEX 표시(`kex-strict-c-v00@openssh.com`)를 기본으로 넣지만(`AbstractSession.java:2746-2769`), `strictKex`는 양쪽이 모두 표시했을 때만 참이 된다(2257행). 중간자가 제안에서 표시를 떼면 이 가드는 비활성이다. 수정 커밋 `abe46877ff`는 strict 여부와 무관하게 첫 키 교환이 끝나기 전의 서비스·비KEX 메시지를 전부 거절하는 `failPreKex()`를 넣는다. 같은 직렬 커밋(`571890deb5`, `f7ab5565be`)은 알 수 없는 서비스 이름의 인증 요청을 조기 종료하고, 인증 서비스가 인증 메시지 외의 것을 받으면 끊게 한다. 권고는 클라이언트 측에만 해당한다고 못 박는다. 클라이언트는 키 교환이 멈춰 데이터를 보낼 수 없으니 공격자가 클라이언트 데이터를 볼 수는 없지만, "어떤 상황에서는 공격자가 채널 데이터를 클라이언트로 보내고 클라이언트가 이를 키 교환이 아닌 채널 데이터로 처리한다"고 적는다(`CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:N/A:N`).

## 공개 PoC는 없다 — 코드가 허용하는 메시지 순서

작성 시점까지 6건 모두에 대해 동작하는 PoC나 실제 악용은 공개되지 않았다. 아래는 위 코드와 RFC 메시지 형식으로 재구성한 순서다. 이 글은 직접 실행하지 않았다.

**CVE-2026-145781 (서버, 인증 전).** 키 교환에 성공한 뒤 클라이언트는 `SSH_MSG_SERVICE_REQUEST`(5)에 문자열 `ssh-userauth`를 담아 보낸다. 서버는 `startService()`에서 새 `ServerUserAuthService`를 만들고 `SSH_MSG_SERVICE_ACCEPT`(6)로 답한다. 곧이어 클라이언트는 틀린 비밀번호로 `SSH_MSG_USERAUTH_REQUEST`(50)를 20번 보낸다. 21번째에서 2.20.1은 `SSH2_DISCONNECT_NO_MORE_AUTH_METHODS_AVAILABLE`로 연결을 끊는다. 대신 20번째를 보낸 직후, 끊기 전에 `SSH_MSG_SERVICE_REQUEST "ssh-userauth"`를 한 번 더 보내면 서버가 인증 서비스를 새로 만들고 카운터가 0이 된다. 다시 20번이 열린다. 이 요청은 형식이 온전한 서비스 요청이라 프로토콜 파서를 우회하지 않는다. 권고가 말하는 "워크플로 강제 실패(Improper workflow enforcement)"가 바로 이 지점이다. 키 교환 뒤 트래픽은 암호화되므로 외부 네트워크 IDS는 서비스 이름을 볼 수 없다. 단서는 서버 쪽에 남는다. Apache SSHD는 debug 로깅에서만 `Accepted service ssh-userauth`(`AbstractSession.java:872`)와 `Received SSH_MSG_SERVICE_REQUEST`를 찍는다. 인증 실패가 임계에 닿기 전에 한 연결에서 인증 요청 수가 주기적으로 0에서 다시 올라가는 모양은 네트워크 장비가 아니라 서버 로그와 인증 이벤트에서 찾아야 한다.

**CVE-2026-113878 (서버, Kerberos/GSS).** `ssh-userauth` 안에서 인증 방식 `gssapi-with-mic`(RFC 4462)를 요청하면 서버가 Kerberos 5 OID를 돌려주고 `context = mgr.createContext(creds)`를 만든다(2.20.1 `UserAuthGSS.java:106-115`). 클라이언트가 토큰을 보내 `acceptSecContext()`가 컨텍스트를 세우고, 그 호출이 돌려주는 반환 토큰이 비어 있으면 2.20.1은 MIC를 받기 전에 `true`를 반환한다. 정상 흐름이라면 그 다음에 `SSH_MSG_USERAUTH_GSSAPI_MIC`(66)를 받아 세션 ID와 사용자 이름·서비스를 묶은 MIC를 `verifyMIC()`로 확인해야 한다. 수정본은 그 메시지를 반드시 기다리고, 무결성 보호가 꺼진 컨텍스트는 아예 거절한다.

**CVE-2026-133125 (서버, 인증 전).** TCP 연결 직후 서버가 보내는 식별 문자열(`SSH-2.0-...`)에 클라이언트가 `\r`(0x0D) 바이트만 계속 흘려보낸다. `\n`이 오지 않으므로 `doReadIdentification()`은 매번 읽기 위치를 되돌리고 `null`을 반환한다. `AbstractSession.messageReceived()`의 `decoderBuffer`는 `putBuffer()`로 받은 만큼만 늘고 `compact()`는 불리지 않는다. 인증 전이고, 한 연결이면 된다.

**CVE-2026-124322 (서버, 인증 후·SCP 셸).** 클라이언트가 처음부터 식별 문자열에 `WinSCP`를 넣어 접속해 인증하고 shell 채널을 연다. 서버가 shell factory로 `ScpCommandFactory`를 쓰면 `selectShellFactory()`가 `this`를 반환하고 `createShell()`이 `ScpShell`을 만든다. 이후 `\n` 없이 데이터를 계속 보내면 `readLine()`의 `StringBuilder`가 무한히 자란다. 수정본은 32k 문자에서 `IOException`으로 셸 세션을 끊는다.

**CVE-2026-120321 (서버, 인증 후·SFTP).** 인증한 SFTP 클라이언트가 파일 열기 요청(`SSH_FXP_OPEN`)에 속성을 함께 보낸다. 파일시스템이 열기 시 속성 지정을 지원하지 않아 `openFile()`이 `UnsupportedOperationException`을 던지면, 2.20.1은 속성 없이 다시 연 뒤 `doSetAttributes()`를 부른다. 이 호출이 실패하면 열린 채널이 그대로 남는다. 같은 요청을 반복해 OS 파일 핸들을 고갈시킬 수 있다.

**CVE-2026-147699 (클라이언트, 키 교환 중).** 중간자가 클라이언트와 서버 사이에서 첫 `SSH_MSG_KEXINIT`의 strict KEX 표시를 떼고(협상은 비엄격 경로로), 첫 키 교환이 끝나기 전에 서비스나 채널 계열 메시지를 클라이언트로 주입한다. 2.20.1은 `failStrictKex()`가 통과한 뒤 `currentService.process()`로 넘긴다. 수정본은 `initialKexDone` 전에는 `DISCONNECT`·`IGNORE`·`UNIMPLEMENTED`·`DEBUG`만 허용하고(strict KEX면 `DISCONNECT`뿐) 나머지는 `SSH2_DISCONNECT_KEY_EXCHANGE_FAILED`로 끊는다.

## 패치 Diff와 2.21.0으로 가는 길

6건의 수정은 모두 2.21.0(그리고 3.0.0-M8)에 들어갔다. GitHub compare `sshd-2.20.1...sshd-2.21.0`은 커밋 43건, `sshd-3.0.0-M7...sshd-3.0.0-M8`은 71건이며 아래 수정 커밋들이 양쪽에 모두 포함된다.

| CVE | 수정 커밋 | 핵심 변경 |
| :--- | :--- | :--- |
| CVE-2026-145781 | `e06df7c1db` | `startService()`가 현재 서비스와 같은 이름이면 새로 만들지 않고 거절 · 캐시 키를 (사용자 이름, 공개키)로 변경 |
| CVE-2026-113878 | `906a367e8d` | 컨텍스트 성립 뒤 MIC를 기다렸다 검증 · 무결성 보호 강제 · 연결 서비스에 `cmd < 80` 거절 |
| CVE-2026-133125 | `e8d5385eb3` | `doReadIdentification()` 전면 재작성 — CR 뒤 LF 강제, 총 바이트 상한, 서버는 `SSH-` 접두사 즉시 검사 |
| CVE-2026-124322 | `39a51bd87c` | `ScpModuleProperties.SHELL_MAX_COMMAND_LENGTH`(`scp-shell-max-command-length`, 기본 32×1024, 최소 1024) 추가 |
| CVE-2026-120321 | `77f1aa0164` | `FileHandle`·`DirectoryHandle` 생성자의 오류 경로를 try 안으로 옮기고 `Throwable`까지 잡아 `close()` |
| CVE-2026-147699 | `abe46877ff` | `failPreKex()` 추가 — 첫 키 교환 전 비KEX 메시지를 strict 여부와 무관하게 거절 |

가장 무거운 145781의 핵심 diff는 `AbstractServerSession.startService()`의 첫 줄이다.

```diff
     public void startService(String name, Buffer buffer) throws Exception {
         ValidateUtils.checkNotNullAndNotEmpty(name, "No service name specified");
-        FactoryManager factoryManager = getFactoryManager();
-        ServiceFactory factory = NamedResource.findByName(name, String.CASE_INSENSITIVE_ORDER,
-                factoryManager.getServiceFactories());
-        Service service = factory == null ? null : factory.create(this);
+        Service service = null;
+        String factoryName = null;
+        if (name != null && !name.equals(currentService.getName())) {
+            FactoryManager factoryManager = getFactoryManager();
+            ServiceFactory factory = NamedResource.findByName(name, String::compareTo, factoryManager.getServiceFactories());
+            if (factory != null) {
+                service = factory.create(this);
+                factoryName = factory.getName();
+            }
+        }
```

이제 실행 중인 서비스 이름을 다시 요청하면 `service`가 `null`로 남아 `SshException(SSH2_DISCONNECT_SERVICE_NOT_AVAILABLE, "Unknown service: " + name)`로 이어지고 세션이 끊긴다. 운영자가 눈여겨볼 점 하나는, 이때 오류 문구가 "Unknown service: ssh-userauth"라는 것이다. 실행 중인 서비스를 재요청한 경우인데도 로그에는 알 수 없는 서비스처럼 보인다. 같은 이름 비교가 `CASE_INSENSITIVE_ORDER`에서 `String::compareTo`로 바뀐 것도 함께 들어갔다.

`CachingPublicKeyAuthenticator` 쪽은 캐시 키를 `username`과 공개키를 함께 든 `PublicKeyWithUser`로 바꾸고, 비교를 `PublicKey.equals()` 대신 `KeyUtils.compareKeys()`로 한다. 인증서(`OpenSshCertificate`)는 캐시하지 않고 매번 위임 인증기에 묻는다.

GSS는 같은 파일이 다른 흐름이 된다. `doAuth()`는 첫 요청이면 `createContext(buffer)`만 하고, 컨텍스트가 선 뒤에는 토큰 유무와 상관없이 `return null`로 다음 메시지를 기다린다. 다음 메시지가 MIC가 아니면 `SSH2_DISCONNECT_PROTOCOL_ERROR`다.

식별 문자열 수정은 2.21.0 릴리스 노트에 "Improve reading the peer's identification string"으로만 적혀 있다. 개행 없는 `\r` 스트림과 16KB 상한 위반을 각각 예외로 끊고, 서버가 클라이언트 preamble을 받아 주던 933행의 관대함도 없앴다. 2.21.0 릴리스 노트는 6건 외에 일반 버그 수정도 나열한다(GH-397 SFTP 디렉터리 이름 끝 슬래시, GH-742 NOFOLLOW_LINKS, GH-929 하트비트 속성, GH-935 `SttySupport` 로캘, "Fix a rare race in key exchanges"), "Potential Compatibility Issues: None"이라고 적는다.

### 지금 쓰는 서버가 영향 범위인지 확인하는 방법

서버가 `org.apache.sshd`를 직접 쓰지 않고 다른 제품의 전이 의존성으로만 들어와 있어도, 클래스 패키지는 `org.apache.sshd` 그대로다. 빌드 결과와 실행 중인 아티팩트에서 버전을 먼저 확인한다.

```bash
# Maven 프로젝트: 끌려오는 sshd 모듈과 버전
mvn dependency:tree -Dincludes=org.apache.sshd
# Gradle
./gradlew dependencies --configuration runtimeClasspath | grep org.apache.sshd
# 배포된 실행 jar(또는 컨테이너 이미지 안 jar)에 박힌 모듈 버전
unzip -l app.jar | grep -E 'sshd-(core|sftp|scp)-[0-9]'
# jar 안 pom.properties를 직접 보는 방법
unzip -p app.jar BOOT-INF/lib/sshd-core-2.20.1.jar META-INF/maven/org.apache.sshd/sshd-core/pom.properties
```

버전이 2.21.0 미만이면 영향 범위다. 항목별 하한이 다르므로 1.x나 2.4 이하라도 안전한 것은 아니다. 145781·133125·147699는 2.x 전 버전, 113878은 0.6.0 이상, 120321은 1.0.0 이상, 124322는 2.5.0 이상이 대상이다. 3.0 계열은 3.0.0-M1~M7이 영향 범위이고 3.0.0-M8에서 수정됐다. 2.x를 쓰는 애플리케이션은 **2.21.0**으로 올리는 것이 기본이고, 3.0 마일스톤은 개발 라인이라 이미 3.0.0-Mx에 올라가 있지 않다면 택할 이유가 없다. 제품이 sshd를 번들해 사용자가 버전만 바꾸기 어려운 경우에는 그 제품의 수정 버전을 기다리는 동안 `dependencyManagement`(Maven)나 `resolutionStrategy`(Gradle)로 2.21.0을 강제하고, API 호환성 테스트를 거쳐야 한다. 릴리스 노트가 "Potential Compatibility Issues: None"이라고 적었더라도 3.0 계열은 2.x와 API가 다르다.

### 패치 전 임시 조치와 그 한계

| 위험 | 지금 할 수 있는 것 | 한계 |
| :--- | :--- | :--- |
| CVE-2026-133125 인증 전 OOM | 2.20.1에서는 `max-identification-size`(기본 16KB) 검사가 서버 경로에 적용되지 않는다(933행 반환 뒤 937행 검사). 출처 IP 제한, JVM `-Xmx`·컨테이너 메모리 상한으로 피해 범위만 줄일 수 있다 | 실질 완화가 아니라 업그레이드가 유일한 해법 |
| CVE-2026-145781 시도 한도 초기화 | `CachingPublicKeyAuthenticator` 래퍼를 빼거나 (사용자 이름, 키) 복합 키 캐시로 직접 교체. 세션 안 `max-auth-requests` 대신 앞단 방화벽·LB의 연결 속도 제한. 서버 debug 로그에서 연결당 인증 요청 수 급변 감시 | 트래픽이 암호화돼 외부 IDS로는 반복 서비스 요청이 보이지 않는다 |
| CVE-2026-113878 GSS MIC 우회 | `GSSAuthenticator`를 설정하지 않았다면 기본 인증 목록에 GSS가 없다(`ServerAuthenticationManager.java:183-185`). 설정했거나 커스텀 `userAuthFactories`에 `gssapi-with-mic`을 넣었다면 즉시 제거 또는 업그레이드 | Kerberos SSO를 실제로 쓰는 서버는 대체 수단이 없다 |
| CVE-2026-124322 SCP 셸 OOM | SCP 셸이 필요 없으면 `scp-enable-scp-shell=false`(2.20.1 기본 `true`). 서버가 shell factory로 `ScpCommandFactory`를 쓰는 구성에서만 경로가 열린다 | SCP 전송에 WinSCP를 쓴다면 끌 수 없다 |
| CVE-2026-120321 SFTP 핸들 누수 | JVM 프로세스의 열린 FD 수(`/proc/<pid>/fd`)를 모니터링·경보, SFTP 계정 최소화 | 누수 자체는 계속된다. 완화가 아니라 조기 탐지 |
| CVE-2026-147699 클라이언트 pre-KEX | 2.20.1도 양쪽이 strict KEX를 협상하면 `failStrictKex()`가 막지만, 중간자가 제안에서 표시를 빼면 꺼진다(2257행). 신뢰할 수 없는 망에서는 업그레이드 | 2.20.1의 가드는 strict KEX 협상에만 걸려 있다 |

업그레이드가 늦어지는 서버라면 133125와 145781을 묶어서 본다. 둘 다 인증 전에, 한 연결로, 기본 설정 그대로 닿는다. 133125는 인증 자체가 필요 없고, 145781은 있으면 세션 안의 시도 제한이 사라진다. 113878과 120321·124322는 GSS 설정, SFTP, SCP 셸이라는 기능 조건이 붙는다. 147699는 반대편, 이 라이브러리로 다른 SSH 서버에 붙는 Java 클라이언트의 문제다.

## 확인되지 않은 것들

- **CVE.org 레코드는 아직 비공개다.** `cveawg.mitre.org` API가 6건 모두 404 `CVE_RECORD_DNE`를 돌려줬고 NVD 조회도 0건이다. 위의 CVSS·영향 범위·제보자 정보는 Apache 권고(oss-sec q4/1343~1348, 2.21.0 릴리스 노트) 기준이다. GitHub Advisory DB에도 `org.apache.sshd:sshd-core`의 새 권고가 없어 Dependabot 경보가 뜨지 않는다.
- 실제 악용, 동작하는 PoC, CISA KEV 등재는 수집 시점에 없다. KEV 카탈로그는 `2026.12.23`판 1,867건 그대로다.
- **제품별 번들 현황은 확인하지 않았다.** 권고에 영향 제품 목록이 없다. 이 글은 특정 제품·서비스가 취약 버전을 쓰는지 조사하지 않았고, 확인한 것은 라이브러리 소스와 아티팩트뿐이다.
- 3.0.0-M8의 릴리스 노트 페이지(`download_3.0.0-M8.html`)는 12월 27일 09시 현재 404다. Maven Central·`downloads.apache.org`에 아티팩트가 있고, GitHub compare에서 같은 수정 커밋이 3.0.0-M8에 포함된 것은 확인했다. 2.21.0 페이지가 나열한 6건의 "announced 2026-12-26" 문구를 3.0.0-M8 페이지에서 직접 본 것은 아니다.
- 아티팩트 공개(12월 17일)와 보안 공지(12월 26일) 사이의 9일 간격에 대한 프로젝트의 설명은 찾지 못했다.
- 133125의 `\r` 스트림 트리거, 145781의 캐시 결합 경로, 113878에서 "반환 토큰이 없는 컨텍스트 성립" 조건은 2.20.1 소스와 diff에서 도출한 해석이다. 권고 문구는 각각 "악성 클라이언트가 유발할 수 있는 OOM", "일련의 이벤트 순서 강제", "MIC 검사 우회"까지만 적는다. PoC는 실행하지 않았다.
- 120321에서 어떤 파일시스템·요청 조합이 `doSetAttributes` 실패로 이어지는지는 권고에 없다. 124322의 WinSCP 판별이 클라이언트 식별 문자열 기반이라는 점(`ScpCommandFactory.java:254`)과 113878이 기본 설정에서 닿지 않는다는 점(`ServerAuthenticationManager.java:183-185`)은 2.20.1 배포 소스에서 확인한 내용이다.
- 2차 보도의 시각은 각 매체 표기를 UTC/KST로 환산했다(Rescana 12-26 17:39 UTC, Radixical 17:44 UTC, Brandefense 20:55 UTC). 이들의 내용은 Apache 권고의 재정리이며 새 사실은 포함하지 않는다.

*참고 자료: [Apache SSHD 2.21.0 Release — Security Fixes](https://mina.apache.org/sshd-project/download_2.21.0.html) · [oss-sec q4/1347 CVE-2026-145781](https://seclists.org/oss-sec/2026/q4/1347) · [q4/1343 CVE-2026-113878](https://seclists.org/oss-sec/2026/q4/1343) · [q4/1344 CVE-2026-120321](https://seclists.org/oss-sec/2026/q4/1344) · [q4/1345 CVE-2026-124322](https://seclists.org/oss-sec/2026/q4/1345) · [q4/1346 CVE-2026-133125](https://seclists.org/oss-sec/2026/q4/1346) · [q4/1348 CVE-2026-147699](https://seclists.org/oss-sec/2026/q4/1348) · [ASF announce thread (CVE-2026-145781)](https://lists.apache.org/thread/ccszbrcwxtlfpokbzv7z5x9rz78b39bg) · [수정 커밋 e06df7c1db](https://github.com/apache/mina-sshd/commit/e06df7c1db2fad2d0f0c671b87fd1b084c187ccc) · [906a367e8d](https://github.com/apache/mina-sshd/commit/906a367e8dcac3f50c3b1a0ddb0c820ad02494d0) · [e8d5385eb3](https://github.com/apache/mina-sshd/commit/e8d5385eb3877128174f1cd99e3dfcd3f7e10d31) · [39a51bd87c](https://github.com/apache/mina-sshd/commit/39a51bd87c840f8fa4cefef2b5f9922d70a672b8) · [77f1aa0164](https://github.com/apache/mina-sshd/commit/77f1aa0164f3d4f7cb3db2134ed1e694b8a5e1d7) · [abe46877ff](https://github.com/apache/mina-sshd/commit/abe46877ff2fbe9bf20a04489376dd1a7d8aa1ca) · [compare sshd-2.20.1...sshd-2.21.0](https://github.com/apache/mina-sshd/compare/sshd-2.20.1...sshd-2.21.0) · [2.20.1 소스 배포판](https://downloads.apache.org/mina/sshd/2.20.1/apache-sshd-2.20.1-src.tar.gz) · [Maven Central sshd-core metadata](https://repo1.maven.org/maven2/org/apache/sshd/sshd-core/maven-metadata.xml) · [CISA KEV Catalog 2026.12.23](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json)*
