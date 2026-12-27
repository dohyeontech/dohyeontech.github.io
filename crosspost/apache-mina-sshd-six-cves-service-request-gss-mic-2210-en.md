---
title: "One service request resets the login limit: Apache MINA SSHD 2.21.0 fixes six CVEs"
subtitle: "CVE-2026-145781 (CVSS 8.1): an Apache MINA SSHD server up to 2.20.1 accepts a repeated SSH_MSG_SERVICE_REQUEST for the already running ssh-userauth service, builds a fresh ServerUserAuthService, and zeroes the per-session failed-login counter (max-auth-requests, default 20). With CachingPublicKeyAuthenticator the session-level cache is keyed by the public key alone, and the advisory says a client can end up authenticating with its own key under another user's name. Six CVEs in all, including a GSS MIC bypass (8.1) and a pre-auth OOM (7.5). Fixed in 2.21.0 and 3.0.0-M8; no exploitation is public as of 27 December."
canonical_url: "https://dohyeontech.github.io/posts/apache-mina-sshd-six-cves-service-request-gss-mic-2210/"
cover_image: "https://dohyeontech.github.io/assets/images/thumb_mina_sshd_six_cves_en.png"
tags: [security, ssh, java, vulnerability]
source_ko: "https://dohyeontech.github.io/posts/apache-mina-sshd-six-cves-service-request-gss-mic-2210/"
---

*This is the English adaptation of the original Korean analysis at [dohyeontech.github.io](https://dohyeontech.github.io/posts/apache-mina-sshd-six-cves-service-request-gss-mic-2210/).*

## A well-formed request erases the session's login budget

At 15:33 UTC on 26 December (00:33 KST on 27 December), Thomas Wolf of the Apache MINA project posted six CVEs to oss-security in quick succession (oss-sec q4/1343–1348, 15:33:26–15:34:48 UTC). The same moment, Apache MINA SSHD 2.21.0's release page listed all six under "Security Fixes", each marked "announced 2026-12-26". Apache MINA SSHD is the Java library applications embed to build SSH servers and clients (`sshd-core`, `sshd-sftp`, `sshd-scp`). The fixed builds are **2.21.0** on the 2.x line and **3.0.0-M8** on the 3.0 development line. The advisories give the affected ranges as below 2.21.0 for 2.x (with per-CVE lower bounds of 0.6.0, 1.0.0 and 2.5.0) and 3.0.0-M1 through 3.0.0-M7 for 3.0.

| CVE | CVSS 3.1 | What it is |
| :--- | :--- | :--- |
| CVE-2026-145781 | 8.1 High | Server accepts a repeated `SSH_MSG_SERVICE_REQUEST` for the running `ssh-userauth` → failure counters reset; with `CachingPublicKeyAuthenticator`, authentication under another user's name |
| CVE-2026-113878 | 8.1 High | MIC check bypassed in server-side `gssapi-with-mic` authentication |
| CVE-2026-133125 | 7.5 High | Pre-auth OOM |
| CVE-2026-124322 | 6.5 Medium | The limited shell for WinSCP (SCP) buffers a newline-less command without limit → server memory exhaustion |
| CVE-2026-120321 | 6.5 Medium | File handle leak on an SFTP error path → OS file handle exhaustion |
| CVE-2026-147699 | 5.9 Medium | Client processes data received before the initial key exchange finishes as service/channel data |

The finders are credited per CVE: CVE-2026-145781 to Özgün Kültekin (wakefield.co), F1Security Team HLML (@HLMLSAMDO) and Vontee of Asiainfo-sec; 113878 to MUTED CYBERSECURITY S.L. and Vontee of Asiainfo-sec; 133125 to Dickson Wu (SEAL & CertiK) and Vontee of Asiainfo-sec; 124322 to Alex Palinkash and Vontee of Asiainfo-sec; 120321 to Wanxin Yin (MegaVector / yaklang.io); 147699 to Fabian Bäumer (Ruhr University Bochum).

The weight sits in the first three. CVE-2026-145781 wipes a session's authentication attempt budget with a single service request sent before login. The default `max-auth-requests` is 20. A client can slice guesses into blocks of 20 on one TCP connection, and if the server wraps its public-key check in `CachingPublicKeyAuthenticator`, the advisory says the client can end up authenticating with its own key under another user's name. CVE-2026-113878 drops the MIC verification in Kerberos SSO setups. CVE-2026-133125 lets an unauthenticated peer push a server JVM into OOM before key exchange over one connection (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H`).

Two conditions that bound the exposure are visible in the code. Server-side `gssapi-with-mic` does not enter the default authentication factory list by itself: `ServerAuthenticationManager.resolveUserAuthFactories()` adds the GSS factory only when `manager.getGSSAuthenticator() != null` (`ServerAuthenticationManager.java:183-185`, 2.20.1). And `CachingPublicKeyAuthenticator` is not instantiated anywhere else in the 2.20.1 source distribution; an application has to wrap its authenticator explicitly. The pre-auth OOM and the service re-request, by contrast, reach a default-configured server. The SCP shell path opens when the server uses `ScpCommandFactory` as its shell factory, in which case `scp-enable-scp-shell` defaults to `true` (`ScpModuleProperties.java:75-76`).

As of 09:00 KST on 27 December there is no public exploitation report, working PoC, or CISA KEV entry. The KEV catalog is still version `2026.12.23`, 1,867 entries. The CVE.org records are still `RESERVED` (the cveawg API returns 404 `CVE_RECORD_DNE`), NVD returns nothing, and GitHub's Advisory Database has no new entry for `org.apache.sshd:sshd-core` (only three from 2021–2023). Dependency scanners will not alert yet; the version has to be checked by hand.

There is also a visible gap in timing. The 2.21.0 and 3.0.0-M8 artifacts shipped on 17 December: the GitHub release was published at 2026-12-17 14:22:24 UTC (23:22 KST), and Maven Central's `sshd-core` metadata carries `lastUpdated` 2026-12-17 11:59:30 UTC. The security notices came nine days later, on 26 December. During that window a dependency resolver could pick up 2.21.0 as an ordinary update without the vulnerabilities being known. The project has published nothing explaining the gap.

| Time (KST) | Event |
| :--- | :--- |
| 2026-10-29 06:33 | 2.20.1 and 3.0.0-M7 published on GitHub — the previous releases |
| 2026-11-15 20:55 | `906a367e8d` Fix server-side GSS auth · `77f1aa0164` Fix file handle leak · `39a51bd87c` ScpShell: limit command line length |
| 2026-11-20 01:47 | `e8d5385eb3` Improve SessionHelper.doReadIdentification() |
| 2026-12-07 00:11 | `e06df7c1db` Tighten service requests |
| 2026-12-11 06:42 | `571890deb5` [server] Fail early on unknown service name |
| 2026-12-12 07:42 | `abe46877ff` Fix state machine · `f7ab5565be` UserAuthService accepts only authentication messages |
| 2026-12-13 22:35 | `b8de1e415a` [maven-release-plugin] prepare release sshd-2.21.0 |
| 2026-12-17 20:59 | 2.21.0 and 3.0.0-M8 published to Maven Central (metadata lastUpdated 11:59:30 UTC) |
| 2026-12-17 23:22 | GitHub releases 2.21.0 and 3.0.0-M8 published |
| 2026-12-27 00:33–00:34 | Six advisories on oss-security (q4/1343–1348); 2.21.0 Security Fixes published |
| 2026-12-27 02:39–02:44 | Secondary coverage begins (Rescana 17:39 UTC, Radixical 17:44 UTC) |
| 2026-12-27 09:00 | At writing: CVE.org RESERVED, NVD empty, GitHub Advisory DB silent, CISA KEV unchanged |

## An SSH service request is a state transition, and 2.20.1 did not remember the state

RFC 4253 section 10 separates SSH's transport layer (key exchange, encryption) from its services. Once key exchange completes, the client sends `SSH_MSG_SERVICE_REQUEST` (5) naming a service, the server answers `SSH_MSG_SERVICE_ACCEPT` (6), and subsequent messages are handled inside that service. Authentication is the `ssh-userauth` service (`SSH_MSG_USERAUTH_REQUEST` 50, `USERAUTH_SUCCESS` 52); channels after login are `ssh-connection`. Secondary coverage (Brandefense) puts it well: "a service request is therefore a state transition, rather than a password or public-key attempt." If the transition does not preserve state, requesting the same name again is enough to restart whatever counters the service holds.

### 1) `startService` makes a new instance even for the same service — CVE-2026-145781

In 2.20.1, `AbstractServerSession.startService()` looks up a factory by name and creates a new service object every time. Nothing compares the name with the service already running.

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

`AbstractSession.handleServiceRequest()` (lines 850–880) calls it after checking only the KEX state, then writes `SSH_MSG_SERVICE_ACCEPT` straight back (875–878). `CurrentService.set()` overwrites `currentName` and `currentService` with the new object and calls `start()` (`CurrentService.java:77-87`). No code closes the previous service object.

The authentication service's counter is an instance field of that object.

```java
// sshd-core/src/main/java/org/apache/sshd/server/session/ServerUserAuthService.java:83-84, 95, 260-283 (2.20.1)
private int maxAuthRequests;
private int nbAuthRequests;
...
maxAuthRequests = CoreModuleProperties.MAX_AUTH_REQUESTS.getRequired(this); // default 20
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

The default `max-auth-requests` is 20 (`CoreModuleProperties.java:584-585`). When `SSH_MSG_SERVICE_REQUEST "ssh-userauth"` arrives again, `factory.create(this)` builds a new `ServerUserAuthService`: `nbAuthRequests` is 0, and `authUserName`/`authService`, bound on the first userauth request, are `null` again. The constructor also calls `s.resetAuthTimeout()` (line 131), restarting the authentication timeout for the session. One limit is built in: the new service's constructor refuses a session that is already authenticated with `Session already authenticated` (lines 90–92), so, as the advisory says, the re-request only works while authentication has not completed.

### 2) The public-key cache on the session outlives the service — CachingPublicKeyAuthenticator

The second half of the advisory — "authenticate with its key but with the name of another user" — comes from the cache class. In 2.20.1, `CachingPublicKeyAuthenticator` stores results in a **session** attribute as `Map<PublicKey, Boolean>`. The map key is the public key alone; the username is not part of it.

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

Because the cache hangs off the `ServerSession` attribute, creating a new `ssh-userauth` service leaves it in place. If the delegate authenticator returned `true` for one username, that result is also returned for another username querying with the same key. The advisory says only that "a client can force a sequence of events that in the end allow it to successfully authenticate with its key but with the name of another user"; it does not spell out the sequence. Those two properties — a re-request creating a fresh auth service, and a session-level positive cache that does not distinguish usernames — are the ingredients that make such a sequence possible, as a reading of the code. The advisory does not confirm the step-by-step procedure.

### 3) With no token to send, it returns success without waiting for the MIC — CVE-2026-113878

In RFC 4462's `gssapi-with-mic`, once the GSS context is established the client sends a MIC (message integrity code, `SSH_MSG_USERAUTH_GSSAPI_MIC` = 66) binding the session ID and the authentication request, and the server verifies it. In 2.20.1, `UserAuthGSS.doAuth()` returns `true` as soon as the context is established if there is no token to send back, without waiting for the MIC.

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

When `out` is non-empty it sends the token and returns `null` ("more messages needed"); when it is empty it returns `established` as is. To the authentication framework, `true` means "this method authenticated the user". The `context.verifyMIC(...)` check at lines 134–162 runs only when a later message arrives after the context is established — which this path has already skipped.

Fix commit `906a367e8d` splits the flow into `createContext()` and `verifyMic()`. Once the context is established it checks `context.getIntegState()` and returns `Boolean.FALSE` if message integrity is not on (RFC 4462 section 3.4); regardless of tokens it returns `null`, waits for the next message, and disconnects with a protocol error if that message is not `SSH_MSG_USERAUTH_GSSAPI_MIC`. The same commit adds a barrier in `AbstractConnectionService.process()`: a command number below `SSH_MSG_GLOBAL_REQUEST` (80) is a protocol error. The commit message notes that a correct client's MIC (66) would have landed at the connection service and been caught.

### 4) CR bytes skip the line-length check — CVE-2026-133125

The advisory says only that a bug in `sshd-core` triggered by a malicious client can lead to pre-auth DoS via OOM. In 2.20.1's `SessionHelper.doReadIdentification()` the spot is visible. When the identification-reading loop meets a carriage return (`\r`) it only raises `needLf` and continues; the line-length check looks at the number of bytes actually accumulated in `data` (`pos`).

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

`\r` does not advance `pos` and loops on, so sending only `\r` never trips the 256-byte line limit (`SessionContext.MAX_VERSION_LINE_LENGTH` = 256, `SessionContext.java:74`). If no newline ever arrives, lines 878–881 rewind the read position and return `null`. The caller, `AbstractSession.messageReceived()`, appends each socket read with `decoderBuffer.putBuffer(buffer)` and returns without `compact()` when `readIdentification()` is `false` (`AbstractSession.java:508-521`). The buffer grows as data arrives. The server path has no cap: the `maxIdentSize` check (lines 937–939) sits after the early return at 933–935 (`server || str.startsWith("SSH-")`), which a server never passes. A continuous stream of `\r` grows `decoderBuffer` to the heap ceiling.

Fix commit `e8d5385eb3` rewrites the function as a byte scan.

```java
// Fix commit e8d5385eb3, SessionHelper.doReadIdentification() (2.21.0)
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

`\r` must now be followed by `\n`, and even without any newline the whole identification is cut off once it exceeds `max-identification-size` (default 16×1024, `CoreModuleProperties.java:471-472`). A server rejects the peer immediately if the first four bytes are not `SSH-`. The line-length limit now applies only to the identification line per RFC 4253 section 4.2 (allowing 4-byte UTF-8 characters in the comment), and preamble lines are accepted only from clients.

### 5) The WinSCP limited shell's unbounded `readLine` — CVE-2026-124322

When a shell is requested, `ScpCommandFactory` hands back its own limited shell if the client's SSH identification string contains `WinSCP`. That `clientVersion` is the string the client sends first on connect, so an authenticated client can simply declare itself WinSCP.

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

`ScpShell.readLine()` accumulates bytes into a `StringBuilder` with no length limit until a newline arrives.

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

Never sending a newline lets one shell session fill the server Java process's heap. The advisory says "a malicious client never sending a newline could exhaust server-side memory of the Java process." Affected: 2.5.0–2.20.1 and 3.0.0-M1–M7, vector `AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N/A:H`.

### 6) A channel left open on an SFTP error path — CVE-2026-120321

When a file is opened with attributes and the filesystem does not support attributes at open (`UnsupportedOperationException`), the `FileHandle` constructor retries without them. It then calls `subsystem.doSetAttributes(...)` **outside** the try block.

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

If `doSetAttributes` at line 94 throws, the freshly opened `channel` has not yet been assigned to `this.fileChannel`, so `close()` cannot reach it. `DirectoryHandle` has the same shape: `fileList = ds.iterator();` (line 64) sits outside the try block (line 66), so if `iterator()` throws the open `DirectoryStream` stays. An authenticated SFTP client can repeat the error path to exhaust OS file handles. The advisory describes only the leak and "OS file handle exhaustion for the Java process of the server"; it does not say which filesystem and request combination makes `doSetAttributes` fail.

### 7) Messages before the initial key exchange fall through to the service — CVE-2026-147699

In `AbstractSession.doHandleMessage()`, `SSH_MSG_SERVICE_REQUEST`, `SERVICE_ACCEPT`, `EXT_INFO` and `NEWCOMPRESS` call `failStrictKex(cmd)` and then proceed. That guard throws **only when strict KEX was negotiated**. Every other command falls through the default branch to `currentService.process(cmd, buffer)`.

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

2.20.1 includes the strict KEX marker (`kex-strict-c-v00@openssh.com`) in the initial KEX proposal by default (`AbstractSession.java:2746-2769`), but `strictKex` becomes true only when both sides send it (line 2257). A man-in-the-middle who strips the marker from the proposal turns the guard off. Fix commit `abe46877ff` adds `failPreKex()`, which rejects service and non-KEX messages before the first key exchange regardless of strict KEX. Companion commits (`571890deb5`, `f7ab5565be`) end unknown-service authentication requests early and make the user auth service disconnect on anything that is not an authentication message. The advisory scopes this one to the client side: the client cannot send data because key exchange is stalled, so the attacker cannot see client data, but "in some circumstances an attacker would be able to send channel data to the client, which the client would process not as part of the key exchange but as channel data" (`CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:N/A:N`).

## No public PoC — the message sequence the code allows

As of this writing no working PoC or exploitation has been published for any of the six. The sequences below are reconstructed from the code and the RFC message formats. This article did not run them.

**CVE-2026-145781 (server, pre-auth).** After key exchange, the client sends `SSH_MSG_SERVICE_REQUEST` (5) carrying `ssh-userauth`. The server's `startService()` builds a new `ServerUserAuthService` and answers `SSH_MSG_SERVICE_ACCEPT` (6). The client then sends 20 wrong-password `SSH_MSG_USERAUTH_REQUEST`s (50); on the 21st, 2.20.1 disconnects with `SSH2_DISCONNECT_NO_MORE_AUTH_METHODS_AVAILABLE`. Instead, right after the 20th and before disconnecting, the client sends `SSH_MSG_SERVICE_REQUEST "ssh-userauth"` once more; the server creates the auth service anew and the counter is 0. Another 20 attempts are open. The request is a structurally valid service request; no parser is bypassed. This is the "improper workflow enforcement" the advisory names. After key exchange the traffic is encrypted, so an external network IDS cannot see service names. The clue sits on the server: Apache SSHD logs `Accepted service ssh-userauth` (`AbstractSession.java:872`) and the received service request only at debug level. A connection whose authentication request count keeps dropping back to zero before hitting the limit shows up in server logs and authentication events, not on network gear.

**CVE-2026-113878 (server, Kerberos/GSS).** Inside `ssh-userauth`, a `gssapi-with-mic` request (RFC 4462) makes the server return the Kerberos 5 OID and create `context = mgr.createContext(creds)` (2.20.1 `UserAuthGSS.java:106-115`). The client sends a token; when `acceptSecContext()` establishes the context and its returned token is empty, 2.20.1 returns `true` before receiving the MIC. The normal flow would then receive `SSH_MSG_USERAUTH_GSSAPI_MIC` (66) and verify with `verifyMIC()` a MIC binding the session ID, username and service. The fixed build always waits for that message and rejects a context without integrity protection.

**CVE-2026-133125 (server, pre-auth).** Right after the TCP handshake, with the server's identification string (`SSH-2.0-...`) on the wire, the client streams `\r` (0x0D) bytes forever. No `\n` arrives, so `doReadIdentification()` rewinds and returns `null` every read, and `decoderBuffer` in `AbstractSession.messageReceived()` grows by whatever `putBuffer()` receives without `compact()`. Pre-auth, one connection.

**CVE-2026-124322 (server, authenticated, SCP shell).** The client connects from the start with `WinSCP` in its identification string, authenticates, and opens a shell channel. If the server uses `ScpCommandFactory` as its shell factory, `selectShellFactory()` returns `this` and `createShell()` builds `ScpShell`. Sending data without `\n` grows `readLine()`'s `StringBuilder` without bound. The fixed build throws `IOException` at 32k characters and ends the shell session.

**CVE-2026-120321 (server, authenticated, SFTP).** An authenticated SFTP client sends file-open requests (`SSH_FXP_OPEN`) carrying attributes. If the filesystem does not support attributes at open, `openFile()` throws `UnsupportedOperationException`; 2.20.1 reopens without them and then calls `doSetAttributes()`. When that call fails, the opened channel is left behind. Repeating the request can exhaust OS file handles.

**CVE-2026-147699 (client, during key exchange).** A man-in-the-middle strips the strict KEX marker from the first `SSH_MSG_KEXINIT` exchange (negotiation proceeds non-strict) and injects service or channel messages into the client before the initial key exchange finishes. 2.20.1 lets them past `failStrictKex()` into `currentService.process()`. The fixed build allows only `DISCONNECT`, `IGNORE`, `UNIMPLEMENTED` and `DEBUG` before `initialKexDone` (only `DISCONNECT` under strict KEX) and disconnects the rest with `SSH2_DISCONNECT_KEY_EXCHANGE_FAILED`.

## Patch diff and the road to 2.21.0

All six fixes are in 2.21.0 and 3.0.0-M8. GitHub's compare `sshd-2.20.1...sshd-2.21.0` lists 43 commits and `sshd-3.0.0-M7...sshd-3.0.0-M8` lists 71, and every fix commit below appears in both.

| CVE | Fix commit | Core change |
| :--- | :--- | :--- |
| CVE-2026-145781 | `e06df7c1db` | `startService()` refuses a name equal to the running service; cache key becomes (username, public key) |
| CVE-2026-113878 | `906a367e8d` | Wait for and verify the MIC after context establishment; require integrity protection; reject `cmd < 80` in the connection service |
| CVE-2026-133125 | `e8d5385eb3` | Rewrites `doReadIdentification()` — CR must be followed by LF, total byte cap, servers require the `SSH-` prefix immediately |
| CVE-2026-124322 | `39a51bd87c` | Adds `ScpModuleProperties.SHELL_MAX_COMMAND_LENGTH` (`scp-shell-max-command-length`, default 32×1024, minimum 1024) |
| CVE-2026-120321 | `77f1aa0164` | Moves error paths in the `FileHandle`/`DirectoryHandle` constructors inside try and closes on `Throwable` |
| CVE-2026-147699 | `abe46877ff` | Adds `failPreKex()` — rejects non-KEX messages before the first key exchange regardless of strict KEX |

The core diff for the heaviest one, 145781, is the first lines of `AbstractServerSession.startService()`.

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

A re-request for the running service name now leaves `service` null, which leads to `SshException(SSH2_DISCONNECT_SERVICE_NOT_AVAILABLE, "Unknown service: " + name)` and disconnects the session. One detail for operators: that error text reads "Unknown service: ssh-userauth". It was a re-request for a running service, but in the log it looks like an unknown service. The name lookup also changed from `CASE_INSENSITIVE_ORDER` to `String::compareTo`.

In `CachingPublicKeyAuthenticator`, the cache key becomes `PublicKeyWithUser` carrying `username` and the key together, compared with `KeyUtils.compareKeys()` instead of `PublicKey.equals()`. `OpenSshCertificate` is no longer cached and every attempt goes to the delegate.

In GSS the same file takes a different flow. `doAuth()` calls `createContext(buffer)` on the initial request; once the context is established it returns `null` regardless of tokens and waits for the next message. A non-MIC next message is `SSH2_DISCONNECT_PROTOCOL_ERROR`.

The identification-string fix appears in the 2.21.0 notes only as "Improve reading the peer's identification string". It throws on a CR stream with no LF and on exceeding the 16 KB cap, and removes the leniency at line 933 that let a server accept client preambles. Beyond the six, the notes list ordinary fixes (GH-397 trailing slashes in SFTP directory names, GH-742 NOFOLLOW_LINKS, GH-929 heartbeat properties, GH-935 `SttySupport` locale, "Fix a rare race in key exchanges") and state "Potential Compatibility Issues: None".

### How to check whether your server is in range

Even when `org.apache.sshd` only arrives as a transitive dependency of another product, the package is still `org.apache.sshd`. Check the version in the build output and in the deployed artifact first.

```bash
# Maven: which sshd modules and versions are pulled in
mvn dependency:tree -Dincludes=org.apache.sshd
# Gradle
./gradlew dependencies --configuration runtimeClasspath | grep org.apache.sshd
# module versions baked into a deployed executable jar (or a jar inside a container image)
unzip -l app.jar | grep -E 'sshd-(core|sftp|scp)-[0-9]'
# read pom.properties inside the jar
unzip -p app.jar BOOT-INF/lib/sshd-core-2.20.1.jar META-INF/maven/org.apache.sshd/sshd-core/pom.properties
```

Any 2.x below 2.21.0 is in range. The lower bounds differ by CVE, so 1.x or 2.4 and below are not safe: 145781, 133125 and 147699 cover all 2.x; 113878 from 0.6.0; 120321 from 1.0.0; 124322 from 2.5.0. On the 3.0 line, 3.0.0-M1 through M7 are affected and 3.0.0-M8 is fixed. Applications on 2.x should go to **2.21.0**; 3.0 is a development milestone and is not a reason to move unless you are already on 3.0.0-Mx. Where a product bundles sshd and the user cannot simply change the version, force 2.21.0 with `dependencyManagement` (Maven) or `resolutionStrategy` (Gradle) while waiting for the vendor's fix, and run compatibility tests. Even with "Potential Compatibility Issues: None" in the notes, the 3.0 line differs in API from 2.x.

### Interim measures before patching, and their limits

| Risk | What you can do now | Limit |
| :--- | :--- | :--- |
| CVE-2026-133125 pre-auth OOM | In 2.20.1 the `max-identification-size` (default 16 KB) check never runs on the server path (line 937 sits after the return at 933). Source IP restriction, JVM `-Xmx` and container memory limits only bound the damage | Not a real mitigation; upgrading is the only fix |
| CVE-2026-145781 attempt-limit reset | Remove the `CachingPublicKeyAuthenticator` wrapper or replace it with a (username, key) cache. Use connection rate limits on a front firewall or LB instead of relying on the in-session `max-auth-requests`. Watch the server debug log for per-connection authentication request counts resetting | Traffic is encrypted; an external IDS cannot see repeated service requests |
| CVE-2026-113878 GSS MIC bypass | Without a `GSSAuthenticator`, the default list has no GSS (`ServerAuthenticationManager.java:183-185`). If one is configured or `gssapi-with-mic` was added to custom `userAuthFactories`, remove it or upgrade immediately | A server actually using Kerberos SSO has no substitute |
| CVE-2026-124322 SCP shell OOM | If the SCP shell is not needed, set `scp-enable-scp-shell=false` (default `true` in 2.20.1). The path opens only when the server uses `ScpCommandFactory` as its shell factory | Cannot be switched off if WinSCP is used for SCP |
| CVE-2026-120321 SFTP handle leak | Monitor and alert on the JVM's open FD count (`/proc/<pid>/fd`); minimise SFTP accounts | The leak continues. Early detection, not mitigation |
| CVE-2026-147699 client pre-KEX | 2.20.1's `failStrictKex()` blocks it when both sides negotiate strict KEX, but a man-in-the-middle can strip the marker (line 2257). Upgrade on untrusted networks | The 2.20.1 guard only works under strict KEX |

If an upgrade has to wait, treat 133125 and 145781 as a pair. Both are reachable pre-auth, over one connection, on default settings. 133125 needs no authentication at all, and 145781 removes the in-session attempt limit once you have a connection. 113878, 120321 and 124322 carry feature conditions — GSS configuration, SFTP, the SCP shell. 147699 is on the other side: the Java client built on this library that connects to other SSH servers.

## What remains unconfirmed

- **The CVE.org records are still not public.** The `cveawg.mitre.org` API returned 404 `CVE_RECORD_DNE` for all six and NVD returns nothing. The CVSS scores, ranges and finders above come from the Apache advisories (oss-sec q4/1343–1348 and the 2.21.0 notes). GitHub's Advisory Database has no new `org.apache.sshd:sshd-core` entry, so Dependabot does not alert.
- No exploitation, working PoC or CISA KEV entry exists at collection time. The KEV catalog is version `2026.12.23`, 1,867 entries.
- **Per-product bundling was not checked.** The advisories list no affected products. This article did not investigate whether any specific product or service ships a vulnerable version; it verified the library source and artifacts only.
- The 3.0.0-M8 release note page (`download_3.0.0-M8.html`) returns 404 as of 09:00 KST on 27 December. Artifacts exist on Maven Central and `downloads.apache.org`, and GitHub's compare shows the same fix commits in 3.0.0-M8. The "announced 2026-12-26" wording on the 2.21.0 page was not seen on a 3.0.0-M8 page.
- No explanation from the project was found for the nine-day gap between the artifacts (17 December) and the advisories (26 December).
- The `\r`-stream trigger for 133125, the cache combination for 145781, and the "context established with no return token" condition for 113878 are interpretations derived from the 2.20.1 source and diffs. The advisory text says only "a bug ... may lead to pre-auth DoS via OOM", "force a sequence of events", and "checking the MIC can be bypassed". No PoC was run.
- For 120321 the advisory does not say which filesystem/request combination makes `doSetAttributes` fail. That the WinSCP match is based on the client identification string (`ScpCommandFactory.java:254`) and that 113878 is unreachable in the default configuration (`ServerAuthenticationManager.java:183-185`) were verified in the 2.20.1 distribution source.
- Secondary coverage timestamps were converted from each outlet's UTC/KST notation (Rescana 17:39 UTC, Radixical 17:44 UTC, Brandefense 20:55 UTC). They restate the Apache advisories and add no new facts.

*Sources: [Apache SSHD 2.21.0 Release — Security Fixes](https://mina.apache.org/sshd-project/download_2.21.0.html) · [oss-sec q4/1347 CVE-2026-145781](https://seclists.org/oss-sec/2026/q4/1347) · [q4/1343 CVE-2026-113878](https://seclists.org/oss-sec/2026/q4/1343) · [q4/1344 CVE-2026-120321](https://seclists.org/oss-sec/2026/q4/1344) · [q4/1345 CVE-2026-124322](https://seclists.org/oss-sec/2026/q4/1345) · [q4/1346 CVE-2026-133125](https://seclists.org/oss-sec/2026/q4/1346) · [q4/1348 CVE-2026-147699](https://seclists.org/oss-sec/2026/q4/1348) · [ASF announce thread (CVE-2026-145781)](https://lists.apache.org/thread/ccszbrcwxtlfpokbzv7z5x9rz78b39bg) · [Fix commit e06df7c1db](https://github.com/apache/mina-sshd/commit/e06df7c1db2fad2d0f0c671b87fd1b084c187ccc) · [906a367e8d](https://github.com/apache/mina-sshd/commit/906a367e8dcac3f50c3b1a0ddb0c820ad02494d0) · [e8d5385eb3](https://github.com/apache/mina-sshd/commit/e8d5385eb3877128174f1cd99e3dfcd3f7e10d31) · [39a51bd87c](https://github.com/apache/mina-sshd/commit/39a51bd87c840f8fa4cefef2b5f9922d70a672b8) · [77f1aa0164](https://github.com/apache/mina-sshd/commit/77f1aa0164f3d4f7cb3db2134ed1e694b8a5e1d7) · [abe46877ff](https://github.com/apache/mina-sshd/commit/abe46877ff2fbe9bf20a04489376dd1a7d8aa1ca) · [compare sshd-2.20.1...sshd-2.21.0](https://github.com/apache/mina-sshd/compare/sshd-2.20.1...sshd-2.21.0) · [2.20.1 source distribution](https://downloads.apache.org/mina/sshd/2.20.1/apache-sshd-2.20.1-src.tar.gz) · [Maven Central sshd-core metadata](https://repo1.maven.org/maven2/org/apache/sshd/sshd-core/maven-metadata.xml) · [CISA KEV Catalog 2026.12.23](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json)*

*Originally published in Korean at [dohyeontech.github.io](https://dohyeontech.github.io/posts/apache-mina-sshd-six-cves-service-request-gss-mic-2210/).*
