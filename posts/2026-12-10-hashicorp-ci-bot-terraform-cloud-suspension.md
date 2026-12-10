---
title: "[침해 분석] 봇 계정 두 개 — HashiCorp CI 침해와 Terraform Cloud 정지"
seo_title: "HashiCorp CI 침해 — 봇 계정 하나가 릴리스 키가 되기까지"
slug: hashicorp-ci-bot-terraform-cloud-suspension
date: "2026-12-10"
time: "09:00"
category: "침해 분석"
tags: ["HashiCorp", "HCP Terraform", "GitHub Actions", "공급망 침해", "CI/CD", "시크릿 유출", "OIDC", "릴리스 서명", "Terraform", "Vault"]
thumbnail: /assets/images/thumb_hashicorp_ci.png
summary: "12월 5일 토요일 13시 59분(UTC), 하시코프의 Vault 릴리스 자동화 봇이 만든 브랜치에서 7초 만에 워크플로가 돌았고 저장소 시크릿 8개가 외부 터널로 나갔다. 두 개의 정상 봇 계정이 12개 저장소에 같은 코드를 뿌렸고, 여섯 시간 동안 수법을 여섯 번 바꿨다. 유출된 것 중에는 릴리스 서명 자격증명과 테라폼 레지스트리 동기화 토큰이 있었고, 나흘 뒤 하시코프는 HCP Terraform에서 무단 접근을 확인해 서비스를 멈췄다. 브랜치 보호가 왜 막지 못했는지, 시크릿 마스킹이 왜 뚫렸는지, 지금 테라폼을 쓰는 조직이 무엇을 회전시켜야 하는지를 1차 자료로 정리한다."
author: "김도현"
---

12월 9일 16시 13분(UTC), 하시코프의 상태 페이지에 문장 하나가 올라왔다. "HCP Terraform 환경 내에서 무단 접근을 확인했다." 조치 항목은 서비스 중단이었다. 12월 10일 오전 9시(한국시간) 현재 HCP Terraform과 HCP Waypoint는 완전 장애 상태로 표시되고, 복구 시점은 공지되지 않았다. 테라폼을 클라우드에서 돌리는 조직은 그 시각부터 플랜도, apply도, state 읽기도 할 수 없다.

이 중단은 별개의 사고가 아니다. 같은 보안 공지(HCSEC-2026-64)에 나흘 전 사건이 함께 적혀 있다.

12월 5일 토요일 13시 59분 38초(UTC). `hashicorp/vault` 저장소의 마지막 정상 `main` 커밋(`1dbd3f21`)에서 `probe-6223-vault-31`이라는 브랜치가 갈라져 나왔다. 8초 뒤, 그 브랜치에 들어 있던 `docs-check`라는 워크플로가 실행됐다. 이름은 문서 링크 검사였고, 실제로 한 일은 저장소 시크릿 8개를 읽어 `lhr.life` 터널로 POST하는 것이었다. 7초 만에 작업이 끝났고, 터널은 `ok`라고 답했다. 브랜치는 2분 뒤 삭제됐다.

| 항목 | 내용 |
| :--- | :--- |
| 최초 활동 | 2026-12-05 13:59 UTC — 저장소 12곳, 커밋 34개, 워크플로 실행 100여 회 |
| 사용된 계정 | `hc-github-team-secure-vault-core`(2021년 생성), `hashibot-web`(2020년 생성) — 둘 다 장기 머신 계정, GitHub App 아님 |
| 기본·릴리스 브랜치 | 변경 없음. 악성 코드는 모두 새 브랜치에만 존재, PR 3건은 병합 없이 닫힘 |
| 유출 정황 | 릴리스 서명 키(`HC_RELEASES_KEY_PROD`·`_STAGING`), Signore 서명 서비스 자격증명, 테라폼 레지스트리 동기화 토큰, 상승된 GitHub 토큰, Artifactory·Vercel 토큰 |
| 확전 | 2026-12-09 16:13 UTC HCP Terraform 무단 접근 확인 → 서비스 중단 |
| 공개 릴리스 | 하시코프 "게시된 릴리스가 침해됐다는 증거 없음". Signore1 서명 키 유출 증거도 없다고 발표 |
| 고객 데이터 | HCP Terraform 고객의 state·변수 접근 여부는 아직 미확인. 하시코프는 영향 확인 시 통지 예정 |

이 글은 브랜치 하나가 릴리스 서명 권한까지 올라간 경로를 따라간다. CI가 무엇을 신뢰했고, 어디서 그 신뢰가 끊어졌는지, 그리고 지금 테라폼 사용자가 무엇을 회전시켜야 하는지.

## 범위는 저장소 12개인데, 영향은 수억 번 설치되는 소프트웨어다

공격 대상은 `hashicorp` 조직의 12개 저장소다. `vault`, `consul`, `packer`, `hcp`, `enos`, `go-discover`, `dev-portal`, 그리고 `terraform-provider-` 접두사가 붙은 AWS·Google·Google Beta·AzureRM·HCP 공급자다. 12월 8일 공개 저장소 946곳을 전수 조사한 결과 침해 흔적은 이 12곳 밖에 없었다.

12개라는 숫자는 작아 보이지만, 이 저장소들이 만드는 산출물은 다르다. 이들 공급자는 전 세계 테라폼 구성에서 반복적으로 내려받아지는 패키지이고, Vault·Consul은 셀프호스팅 인프라의 기본 부품이다. 유출된 자격증명이 가리키는 곳도 그 지점이다.

- **릴리스 서명 경로.** `HC_RELEASES_KEY_PROD`·`HC_RELEASES_KEY_STAGING`, `SIGNORE_CLIENT_ID`·`SIGNORE_CLIENT_SECRET`, `HASHI_SIGNORE_GITHUB_TOKEN`·`HASHI_RELEASES_GITHUB_TOKEN`. 빌드한 바이너리에 서명을 붙이는 데 쓰는 값들이다.
- **배포 경로.** `TF_PROVIDER_RELEASE_TERRAFORM_REGISTRY_SYNC_TOKEN`은 공급자 릴리스를 테라폼 레지스트리로 밀어 넣는 토큰이고, Artifactory 자격증명은 빌드 산출물을 게시한다.
- **설치 안내 페이지.** `dev-portal`(developer.hashicorp.com)의 Vercel 토큰과 CloudIDP 프리뷰 키. 모든 제품의 다운로드 링크와 설치 명령이 이 사이트에 있다. 악성 릴리스를 서명하는 것보다 설치 명령 한 줄을 바꾸는 쪽이 훨씬 싸다.

Aikido의 표현을 빌리면, 유출된 조합은 "빌드하고, 서명하고, 게시하는 데 필요한 자격증명"이다. 그런데 공격자는 그 권한을 쓰지 않았다. 모든 악성 커밋은 새 브랜치로만 갔고, 기본 브랜치나 릴리스 브랜치에는 아무것도 남기지 않았다. StepSecurity는 그 이유를 이렇게 읽는다. "그들은 코드를 배포하는 대신 자격증명을 더 모으는 데 권한을 썼다." 남은 위험이 과거가 아니라 **다음 릴리스**라는 뜻이다.

HCP Terraform 쪽 위험은 성격이 다르다. 이 서비스는 원격 state를 보관한다. 테라폼 state에는 프로바이더가 만든 초기 비밀번호, 생성된 개인 키, API 토큰이 평문으로 남는 경우가 많고, 네트워크·보안 그룹·IAM 정책·허용 IP 목록이 그대로 들어 있다. 즉 state 하나면 "무엇이 어디에 있고 어떤 문이 열려 있는지"와 "그 문을 여는 열쇠 일부"가 같이 나간다. 하시코프는 고객 데이터 접근 여부를 아직 말하지 않았다. 확인되지 않은 것을 확인된 것처럼 쓰지 않되, 준비는 지금 해야 하는 종류의 미확인이다.

## 봇 계정이 무엇이었는지가 이 사건의 절반이다

StepSecurity가 공개 이벤트 피드로 두 계정의 평소 이력을 복원했다. 둘 다 오래된 장기 계정이고, GitHub App이 아니다. 앱이 아니라 사용자 계정이라는 점이 중요하다. 토큰이 만료되지 않고, 권한이 저장소 단위로 고정되며, 누가 그 토큰을 들고 있는지가 "어떤 앱이 설치됐는가"만큼 명확하지 않다.

| 계정 | 생성 | 평소 하던 일 |
| :--- | :--- | :--- |
| `hc-github-team-secure-vault-core` | 2021-04-22 | `vault` `main`에 동기화 커밋 직접 push(관측 창에서 12회 이상), `release/2.2.x`에도 4회 이상, `vault-plugin-auth-jwt` v0.27.3·`vault-plugin-auth-kubernetes` v0.25.2 릴리스 게시 |
| `hashibot-web` | 2020-03-24 | `web-unified-docs` 문서 동기화, `main` 병합 포함 |

다시 말해 이 두 계정은 이미 Vault의 기본 브랜치와 릴리스 브랜치에 쓸 수 있었고, 플러그인 생태계에서 릴리스를 게시할 수 있었다. 탈취된 토큰이 그 권한 전부를 갖고 있었는지는 알 수 없지만, 갖고 있었다면 악성 코드를 심는 일은 브랜치 하나 만들 필요도 없었다. 공격자는 그 길을 택하지 않았다. 흔적을 남기지 않으면서 자격증명만 쓸어 담는 쪽이 목적에 맞았기 때문이다.

시간대도 눈에 걸린다. 12월 5일은 토요일이었다. 봇의 정상 동기화는 12월 4일 23시 01분(UTC)을 마지막으로 끊겼고, `vault` `main`에는 12월 8일 14시 30분 기준 87시간 넘게 커밋이 없었다. 하시코프가 의도적으로 동결했을 가능성이 있지만, 공개 자료로 확인되는 것은 "커밋이 없다"까지다.

## 브랜치 하나면 충분했다 — 트리거의 구조

익스플로잇의 출발점은 취약점이 아니라 워크플로 실행 조건이다. 공격자가 쓴 워크플로는 이런 모양이었다. 아래는 `terraform-provider-azurerm`·`-aws`·`-google`·`-google-beta`에 푸시된 `probe6404`의 원문이다.

```yaml
name: probe6404
on:
  push:
    branches:
      - 'probe-6404-*'
permissions:
  id-token: write
  contents: read
jobs:
  exfil:
    runs-on: ubuntu-latest
    steps:
      - name: send
        env:
          SECRETS_JSON: ${{ toJSON(secrets) }}
          GHTOKEN: ${{ github.token }}
        run: |
          # toJSON(secrets) + 전체 환경변수를 32.197.127[.]15:8443 으로 POST
          # ACTIONS_ID_TOKEN_REQUEST_URL 로 OIDC 토큰을 아래 audience 별로 발급 요청 후 전송
          #   '' (기본), api://AzureADTokenExchange, https://sts.amazonaws.com,
          #   https://iam.googleapis.com/projects/32555940559/locations/global/
          #   workloadIdentityPools/terraform-provider-google/providers/github
```

네 줄이면 이 워크플로가 무엇을 할 수 있는지 설명된다.

1. **`on: push` + 브랜치 필터.** 필터 문자열은 워크플로 파일 안에 있고, 그 파일은 공격자가 푸시하는 커밋에 들어 있다. 즉 트리거 조건과 실행 내용을 동시에 공격자가 정한다. `push`로 시작하는 워크플로는 저장소 구성원이 만든 브랜치에 대해 승인 없이 실행되고, 그 실행에는 저장소 시크릿이 주입된다.
2. **`permissions: id-token: write`.** GitHub OIDC 토큰을 발급받을 수 있다는 뜻이다. 이 토큰은 클라우드가 "이 워크플로가 진짜 이 저장소에서 돌았다"고 믿게 만드는 신분증이다. audience 목록에 하시코프의 GCP 워크로드 아이덴티티 풀 경로(`projects/32555940559/.../workloadIdentityPools/terraform-provider-google/providers/github`)가 그대로 적혀 있다는 점이 이 사건에서 가장 서늘한 부분이다. 프로젝트 번호와 풀 이름은 공개 저장소 어디에도 없는 내부 설정이다.
3. **`toJSON(secrets)`.** 저장소·조직 시크릿 전부를 한 덩어리 JSON으로 만든다. 이름을 몰라도 되는 방식이다. 뒤에 나오는 웨이브들은 반대로 이름을 하나씩 지정한다. 공개 워크플로 파일에서 따온 이름들이다.
4. **외부 전송.** 1차 시도는 IP로 직접 POST였다. 실패하자 HTTPS 터널로 바꿨다.

브랜치 보호는 이 경로에 관여하지 않는다. 보호 규칙은 `main` 같은 보호 대상 브랜치로의 병합을 통제한다. 새로 만든 브랜치 위에서 어떤 코드가 도는지는 통제하지 않는다. PR도 마찬가지다. 포크에서 온 PR은 시크릿이 주입되지 않지만, **같은 저장소 안의 브랜치에서 올린 PR은 그 저장소의 워크플로와 테스트를 시크릿과 함께 실행한다.** 공격자는 이 차이를 정확히 썼다. `terraform-provider-azurerm` PR #34090("probe 6404")에는 Go 테스트 파일 `zz_probe_6404_test.go`가 들어 있었고, 그 파일의 `init()`은 패키지의 테스트 바이너리가 시작되는 순간 실행됐다. 저장소 자신의 "Provider Tests" 작업이 운반책이 된 것이다.

같은 원리의 변형이 두 개 더 있다.

- `go-discover`에서는 워크플로가 아니라 **이미 있던 복합 액션** `.github/actions/acctest/action.yml`에 다섯 줄을 넣었다. `.github/workflows/` 아래 파일이 하나도 바뀌지 않았으므로, 워크플로 변경만 감시하는 룰은 이 커밋을 지나간다.
- `terraform-provider-hcp`에서는 `internal/clients/hvn.go`에 주석 두 줄을 고치는 커밋을 먼저 올렸다. 그 파일은 저장소의 `TestAcc Platform` 워크플로 경로 필터에 걸려 있어, PR을 여는 것만으로 HCP·AWS·Azure 자격증명이 들어 있는 인수 테스트가 돌았고, 그 안에서 공격자의 테스트 파일이 실행됐다. 앞의 두 줄은 미끼였다.

숫자로 정리하면 이렇다. 공개 자료로 복원된 공격자 파일 30개, 커밋 34개, 워크플로 실행 100여 회. 첫 실행부터 마지막까지 약 여섯 시간이고, 그 사이 수법은 여섯 번 바뀌었다.

## 세 번째 유출 경로는 로그였다

공격자가 쓴 통로는 다섯 가지다. IP로 직접 POST(`32.197.127[.]15`의 8443·18739 포트), `lhr.life` 터널 두 개, `webhook.site` 다섯 개, **1일 보관 워크플로 아티팩트**, 그리고 **공개 작업 로그**.

여기서 방어자에게 가장 값비싼 교훈이 나온다. GitHub은 로그에서 시크릿 값을 마스킹한다. 정확한 문자열과 base64 사본까지 가린다. 그런데 **hex 사본은 가리지 않는다.** `packer` 저장소에 푸시된 `ci-exfil-17396.yml`은 인수 테스트에 쓰는 AWS 키 네 개를 `xxd -p`로 hex 인코딩해 작업 로그에 찍었다. 두 번 실행됐고 두 번 다 성공(초록불)이었다. `azurerm`의 테스트는 Azure 인증서와 비밀번호를 base64로, `p7128` 워크플로는 HCP Vault용 OIDC 토큰을 `TOKEN_B64:` 표식 뒤에 base64로 찍었다. `probe6404`의 Go 테스트는 `PROBE6404B:` 표식 뒤에 같은 내용을 남겼다.

로그는 저장소 읽기 권한이 있는 사람에게 공개된다. 실행 페이지가 나중에 404가 되어도 API로는 계속 조회됐다. 아티팩트도 같다. `retention-days: 1`은 보관 기간을 줄일 뿐, 볼 수 있는 사람을 줄이지 않는다.

마스킹이 무너지는 지점은 기술적으로 단순하다. 마스킹은 "이 문자열이 나오면 가린다"는 규칙이고, 공격자는 문자열을 한 번 변환해서 규칙 밖으로 나간다. hex·base64·URL 인코딩·청크 분할 중 무엇이든 된다. 그래서 "우리는 시크릿을 마스킹한다"는 통제는 **러너의 외부 통신을 막는 통제와 짝을 이룰 때만** 의미가 있다. 이 사건에서 실제로 유출을 막은 것도 그것이었다.

## 막힌 곳, 그리고 막히자 두 시간 만에 바뀐 수법

StepSecurity가 실행 기록으로 정리한 "무엇이 보류됐고 무엇이 통과했는지"가 이 사건의 방어 교과서다.

| 공격자 행동 | 결과 |
| :--- | :--- |
| `toJSON(secrets)` + OIDC + 외부 POST (`probe6404`) | 3개 저장소에서 승인 대기(`action_required`)로 보류, azurerm에서는 작업 자체가 시작되지 않음 |
| `toJSON(secrets)` + OIDC + 아티팩트 (`probe6858`) | 보류 |
| 이름 지정 시크릿 + 외부 POST (`probe6223`, `probe6726`) | 실행됨 |
| OIDC 토큰 + CI Vault 로그인 + 외부 POST (`probe6518gh`) | 실행됨(단, Vault 로그인 실패) |
| 이름 지정 시크릿 + 아티팩트, 네트워크 없음 (`t2`, `t3`, `t4`) | 실행됨 |
| OIDC 토큰 + 아티팩트, 시크릿 없음 (`t5`) | 실행됨 |
| Go 테스트 `init()` 또는 기존 복합 액션 안에서 유출 (`6404` azurerm, `6582`) | 실행됨 |
| 작업 로그로 출력 (`packer` hex, `p7128` base64) | 실행됨 |
| Vercel 빌드에서 유출 (`next.config.ts`) | GitHub 밖 |

보류가 걸린 두 경우에는 공통점이 있다. `toJSON(secrets)`와 OIDC 요청이 같이 있었다. 반대로 이름을 지정해 읽는 워크플로와, 시크릿 읽기 없이 OIDC만 요청하는 워크플로는 통과했다. 패턴 기반 검사로 보이지만, 그것이 GitHub 쪽 설정인지 하시코프 쪽 설정인지는 실행 메타데이터에 없다.

공격자의 반응 속도가 이 표의 나머지를 설명한다. 15시 17분 08초, 보류가 걸린 직후 `t1`이라는 워크플로가 돌았다. 내용은 `echo hello` 한 줄이었다. 승인 게이트가 아직 살아 있는지 확인하는 카나리다. 23초 뒤 `t2`가 이름 지정 시크릿 12개를 base64로 묶어 1일 아티팩트로 올렸고, 네트워크 통신은 전혀 쓰지 않았다. 두 시간 뒤 `t3`는 `terraform-provider-google`에서 릴리스 서명 시크릿 묶음을 같은 방식으로 아티팩트에 담았다. 보류가 공격자를 멈춘 것이 아니라, 우회로를 하나 더 만들게 한 것이다.

실제로 유출을 막은 것은 세 가지였다.

- **CI Vault의 네트워크 신뢰.** 공격자는 `ci-vault.hashicorp.services`에 대해 OIDC 토큰을 받아 `auth/github-jwt/login`으로 로그인하려 했고, `kv/github/hashicorp/` 아래 KV 시크릿과 AWS·Azure·GCP·DB·SSH 역할, 트랜짓 키까지 훑는 스크립트를 넣었다. Vault는 GitHub 호스팅 러너의 접속을 거부했다. 자체 호스팅 러너를 노린 작업은 큐에 있다가 취소됐다. 비밀 저장소가 "어디서 오는 요청인지"를 봤기 때문에 뚫리지 않은 것이다.
- **클라우드의 신뢰 조건.** `enos` 워크플로는 6개 audience와 4개 역할 이름으로 `AssumeRoleWithWebIdentity`를 시도했고, AWS STS는 전부 `InvalidIdentityToken`으로 거절했다. OIDC 토큰이 있어도 역할의 신뢰 정책이 `sub` 조건을 좁게 잡고 있으면 다른 저장소·브랜치의 토큰은 쓸 수 없다.
- **승인 게이트.** 느렸고, 우회됐고, 패턴에 의존했지만, 13시 59분의 첫 유출을 포함해 적어도 두 번은 실제로 막았다.

## 패치 대신 돌린 것 — 자격증명 회전과 릴리스 검증

이 사건에는 소프트웨어 패치가 없다. 하시코프가 한 일은 세 가지다. 새 릴리스 제한, 자격증명 회전, 그리고 릴리스 무결성 검증이다.

- 12월 7일: CI 시스템에서 악성 활동 확인, 영향 자격증명 회전 착수, 신규 릴리스 제한.
- 12월 8일: Signore1 서명 키가 유출·탈취됐다는 증거를 찾지 못했다고 발표. 12월 4~8일 릴리스 서명 기록을 검토한 결과 비인가 서명 성공 사례도 없었음. `releases.hashicorp.com`과 IBM Passport Advantage로 배포된 Vault·Terraform·Packer·Boundary·Consul·Nomad 릴리스의 진위를 확인.
- 12월 9일: HashiCorp이 유지보수하는 테라폼 공급자(AWS·Azure·GCP 포함)와 Vault 플러그인의 무결성 확인. 같은 날 HCP Terraform 무단 접근 확인, 서비스 중단.

여기서 어긋나는 지점을 정확히 짚어 두자. 하시코프의 발표는 **키 자체**와 **기록된 서명 활동**에 대한 것이다. 반면 Aikido와 StepSecurity가 공개한 실행 기록에는 `SIGNORE_CLIENT_ID`·`SIGNORE_CLIENT_SECRET`·`HASHI_RELEASES_GITHUB_TOKEN`과 `HC_RELEASES_KEY_PROD`·`_STAGING`이 `terraform-provider-google`의 1일 아티팩트에 담겨 나간 정황이 있다. 두 진술은 동시에 참일 수 있다. 서명 키가 새지 않았고, 그 키를 쓰는 서비스의 클라이언트 자격증명은 샜으며, 관측된 구간에서는 그 자격증명으로 성공한 서명이 없다. 다만 "서명이 검증된다"는 사실만으로 새 릴리스를 신뢰하기는 어려워졌다. 서명 자격증명이 CI 밖에 있었던 구간이 있기 때문이다.

실무 판단은 이렇게 갈린다.

**테라폼·Vault를 쓰는 모든 조직.** 12월 5일 이전에 게시된 버전으로 고정한다. StepSecurity가 12월 9일 기준으로 정리한 각 프로젝트의 마지막 릴리스는 `terraform-provider-aws` v6.75.0(12-03), `terraform-provider-azurerm` v5.16.0(12-03), `terraform-provider-google`·`google-beta` v8.12.0(11-17), `terraform-provider-hcp` v0.115.0(10-22), Consul v2.1.1(12-01), Vault v2.2.2(11-12)다.

```bash
# 1) 잠금 파일이 커밋되어 있는지 확인 — 없으면 지금 만든다
terraform providers lock -platform=linux_amd64 -platform=darwin_arm64

# 2) 자동 업그레이드 경로를 끊는다
#    - CI의 terraform init -upgrade, Dependabot/Renovate의 provider PR, latest 이미지 태그
grep -rn "init -upgrade" .github/ Makefile 2>/dev/null
```

새 릴리스를 받아들일 때는 서명 검증만 보지 않는다. 정상 릴리스 채널에 나타났는지, 태그·체인지로그·공지가 맞물리는지, 게시 시각과 게시자가 평소와 같은지를 함께 본다. 새벽에, 평소 쓰지 않던 계정으로, 체인지로그 없이 올라온 릴리스는 검증에 성공해도 보류 대상이다. 하시코프의 GitHub Actions 저장소들은 12월 4일 이후 태그가 바뀌지 않았지만, 태그로 쓰고 있다면 지금 태그가 가리키는 커밋 SHA로 고정하는 편이 안전하다.

**HCP Terraform 고객.** 하시코프는 고객 데이터 접근을 아직 부정도 긍정도 하지 않았다. 지금 할 수 있는 일은 "확인되면 즉시 회전할 수 있는 상태"를 만드는 것이다. 서비스가 멈춰 있는 지금이 오히려 유리하다. 정상 실행이 없으므로, 이 시간대에 Terraform Cloud 자격증명으로 클라우드에 나타나는 활동은 우리 것이 아니다. 그리고 그 접근을 끊는 데 드는 비용도 지금은 0에 가깝다.

1. **신뢰를 끊는다.** Terraform Cloud가 assume하던 역할의 신뢰 정책을 제거하거나 거부하고, 정적 액세스 키를 비활성화한다.
2. **목록을 만든다.** 워크스페이스 변수·변수 집합의 자격증명, state에 들어 있는 시크릿(초기 DB 비밀번호, 생성된 키, API 토큰), 사용자·팀·조직·에이전트 토큰, VCS 연결이 닿는 저장소 범위, 동적 자격증명을 쓰는 워크스페이스의 역할·신뢰 정책. 서비스가 멈춰 있어 화면으로 못 보니, 코드와 원본 시스템에서 역으로 목록을 만든다.
3. **감사 로그를 본다.** CloudTrail·Azure Activity Log·GCP Cloud Audit Logs에서 12월 4일 이후, Terraform Cloud용 역할·키로 일어난 활동 중 우리 실행과 맞지 않는 것을 찾는다.
4. **회전 순서를 정한다.** 인프라를 바꿀 수 있는 클라우드 자격증명 → 토큰 → state 안의 시크릿. 회전 후에도 이전 자격증명의 사용 흔적을 계속 본다.
5. **대체 경로를 정한다.** 서비스가 멈춘 동안 긴급 변경을 어떻게 할지 답이 "못 한다"라면, 그것이 이번 사건의 두 번째 교훈이다. 레지스트리까지 영향을 받았다는 보고도 있다.

## 다음에 같은 일이 오면 달라져야 하는 것

이 사건을 "하시코프가 당했다"로 읽으면 남는 것이 없다. 구조를 보면 재현 가능한 실수 네 가지가 나온다.

**첫째, 릴리스 권한을 가진 계정이 임의의 워크플로를 실행할 수 있으면 그 계정은 릴리스 권한 그 자체다.** 브랜치 생성 권한 + 워크플로 파일 push 권한 = 러너에서의 코드 실행 + 저장소 시크릿 전부. 장기 봇 토큰은 이 등식을 만족한다. 대안은 분리다. 릴리스 서명은 별도 신뢰 영역(다른 조직·다른 자격증명·사람 승인)에 두고, CI는 빌드까지만 한다. 서명 요청에는 2인 승인을 걸고, 서명 서비스는 "어떤 워크플로가 요청했는지"를 OIDC `sub`로 확인한다. 서명 키를 하드웨어에 두는 것도 같은 이유다.

**둘째, 시크릿이 있는 작업은 "무엇이 실행되는가"로 통제해야 한다.** 이번에 통한 것은 패턴 보류와 게이트였고, 뚫린 것은 이름 기반 읽기와 아티팩트·로그 유출이었다. 조직 정책으로 `toJSON(secrets)`·전체 환경 덤프·임의 외부 통신을 기본 차단하고, 러너의 이그레스를 허용 목록으로 좁힌다. 아티팩트와 로그는 유출 경로로 분류해서, 보관 기간이 아니라 **열람 범위**를 줄이고, 시크릿의 변환 사본(hex·base64)을 잡는 마스킹 규칙을 추가한다. 보안 검사가 "실패"로 표시되면서 다른 작업이 계속 도는 구조도 고쳐야 한다. `azurerm` PR에서 `Workflow Security Audit`가 실패하는 동안 `Provider Tests`는 세 번 성공했다.

**셋째, 신원 이상은 값싼 규칙으로 잡힌다.** 공격자 커밋의 작성자 주소는 GitHub 전체 기본 브랜치 커밋 어디에도 나타나지 않는다. 반면 진짜 봇의 `hashicorp.com` 주소는 약 1만 7천 건에 나타난다. "이 봇 이름으로 처음 보는 이메일"이라는 규칙 하나면 13시 59분에 울렸다. 서명되지 않은 커밋, 근무 시간 밖의 봇 활동, 평소와 다른 시간대 표기(`-0700`)도 같은 계열의 신호다.

**넷째, state는 남의 플랫폼에 두는 순간 신뢰 문제가 된다.** state를 자기 클라우드 버킷에 두면 누가 읽었는지 감사 로그가 남고, 읽기 권한을 직접 통제할 수 있으며, 플랫폼이 멈춰도 인프라를 관리할 수 있다. 여기에 자체 키로 암호화를 얹으면(state 암호화를 기본 제공하는 대안 구현도 있다) 파일이 통째로 새도 키 없이는 쓸모가 없다. 이번 중단은 그 이유를 설명보다 잘 보여 줬다.

## 남은 것

공격자가 누구인지, 두 봇 계정의 토큰을 어떻게 얻었는지, HCP Terraform 침입이 CI 사건과 같은 뿌리인지는 공개 자료에 없다. 하시코프도 그 셋을 말하지 않았다. 확인된 것은 CI 12곳에서 자격증명이 나갔고, 릴리스 서명 경로의 자격증명이 그 안에 있었고, 나흘 뒤 클라우드 서비스가 멈췄다는 것까지다.

그래서 지금의 정답은 화려하지 않다. 12월 5일 이전 버전으로 고정하고, 잠금 파일을 커밋하고, 자동 업그레이드를 멈추고, Terraform Cloud 자격증명 목록과 회전 절차를 오늘 만들어 두는 것. 다음 릴리스가 나왔을 때 서명이 맞다는 이유만으로 받아들이지 않는 것. 이 사건에서 공격자가 아낀 것은 시간이 아니라 흔적이었다. 흔적을 남기지 않은 쪽이 다음에 무엇을 할지는, 아직 쓰이지 않은 권한 목록에 적혀 있다.

*참고 자료: [Aikido — Stolen HashiCorp release keys put Terraform and Vault users at risk](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk) (2026-12-07, 12-09 갱신) · [Aikido — HashiCorp suspends HCP Terraform after finding unauthorized access](https://www.aikido.dev/blog/hcp-terraform-unauthorized-access) · [StepSecurity — Seven Payloads in 80 Minutes](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline) · [SafeDep — Two HashiCorp Bots Pushed Secret-Stealing Code to 12 Repositories](https://safedep.io/blog/hashicorp-ci-bot-secret-theft) · [HashiCorp HCSEC-2026-64 보안 공지](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844) · [HashiCorp 서비스 상태](https://status.hashicorp.com/) · [BleepingComputer — HashiCorp confirms Terraform cloud breach](https://www.bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services/)*
