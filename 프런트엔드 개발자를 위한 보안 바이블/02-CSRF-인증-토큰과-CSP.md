## 문맥에 맞는 이스케이프

XSS 방어는 단순히 이스케이프 처리만으로 완벽해지지 않는다. **데이터가 출력되는 문맥에 맞는 방법**을 써야 한다.

### 상황 1 — HTML 콘텐츠 컨텍스트

`div`, `p`, `h1` 등 태그 사이에 사용자 입력을 출력할 때.

- React/Vue/Angular의 `{}`, `{{ }}` 데이터 바인딩이 여기 해당한다.
- `textContent`를 쓴다.

### 상황 2 — 속성 컨텍스트

- `href` 속성 안의 특정 문자를 이스케이프해도 **브라우저가 원래 문자로 해석해 실행할 수 있다.**
- `href`, `src`처럼 URL을 다루는 속성에서는 **URL 스키마 검증이 최우선**이다.
- `value`나 `width` 같은 값에 넣을 때도 위험하다. 따옴표와 공백에 대한 이스케이프가 필요하다.

### 상황 3 — JavaScript 컨텍스트

사용자 입력을 `<script>` 태그 안의 JavaScript 문자열 값으로 넣어야 할 때.

- `<script>` 안에서는 JavaScript 코드로 인식되어 **이스케이프 문자를 원래 문자로 디코딩**한다. 그래서 위험하다.
- **HTML 이스케이프가 소용없다.**
- 사용자 입력을 JSON 문자열로 변환하는 것이 좋은 방법이다. `JSON.stringify`는 유니코드 문자, 따옴표, 백슬래시를 JavaScript 문자열 규칙에 맞게 이스케이프해준다.

### 상황 4 — CSS 컨텍스트

`style` 속성이나 `expression()`, `url()` 같은 CSS 함수가 악용될 수 있다.

## 정화(Sanitize)와 이스케이프(Escape)의 차이

| | 이스케이프 | 정화 |
| --- | --- | --- |
| 동작 | 모든 문자를 무력화해 단순 텍스트로 취급 | 위험한 태그·속성을 제거해 안전한 HTML로 재구성 |
| 결과 | 일반 문자열 (HTML 기능 상실) | HTML 문자열 (허용된 서식 유지) |
| 쓸 때 | HTML 서식이 필요 없을 때 | HTML 서식을 유지해야 할 때 |
| 도구 | React `{}` 바인딩, `textContent` | DOMPurify, js-xss |

공격자들은 상상하지 못한 우회 기법을 끊임없이 발견해낸다. 그래서 **직접 만들지 말고 검증된 도구(DOMPurify)를 써야 한다.**

## CSRF (Cross-Site Request Forgery)

공격자가 **사용자의 브라우저를 대리인으로 삼아**, 사용자의 인증 정보(쿠키)를 도용해 의도하지 않은 요청을 서버에 보내도록 위조하는 공격.

- SOP는 **응답을 JavaScript가 읽지 못하게 막는 정책**이다. 요청 자체를 보내는 것은 막지 않는다.
- 쿠키가 자동으로 첨부되는 특성을 이용한다.

### 성립 조건 세 가지

| 조건 | 설명 |
| --- | --- |
| 요청이 예측 가능해야 한다 | 대부분의 웹사이트는 API 구조가 고정되어 있어 만족하기 쉽다 |
| 인증 방식이 쿠키 기반이어야 한다 | 토큰을 `Authorization` 헤더로 보내면 자동 전송되지 않아 성립하지 않는다 |
| 사용자가 대상 사이트에 로그인한 상태여야 한다 | |

상당수의 웹사이트가 이 조건을 만족한다.

### XSS와의 차이

| | 악성 코드가 실행되는 곳 |
| --- | --- |
| XSS | **피해자 웹사이트** 위에서 |
| CSRF | **공격자 웹사이트** 위에서 |

## 전통적인 방어법

SameSite 쿠키가 보급되기 전까지 쓰던 방법들.

### Referer 헤더 체크

페이지 이동이나 리소스 요청 시 HTTP 요청 헤더에 포함되는 `Referer` 값으로 검증한다.

**단점**

- 개인정보 설정에 따라 헤더가 없을 수 있다. 정상 사용자를 차단할 수 있다.
- HTTPS → HTTP 이동 시에는 전송되지 않는다.
- `Referrer-Policy`로 전송을 제어할 수 있다.
- 헤더 위조가 가능하다.

### CSRF 토큰 패턴

서버가 발급한 토큰으로 검증한다.

**단점**

- 구현이 복잡하다. 개발자에게 부담이다.
- 서버가 상태를 유지해야 해서 확장성에 불리하다.
- 사용자가 여러 탭을 열어놓으면 탭마다 다른 토큰이 발급될 수 있다.

**보안적으로는 강력하지만 비용이 든다.**

## 최신 방어법 — SameSite 쿠키 속성

| 값 | 동작 |
| --- | --- |
| `Strict` | 가장 엄격하게 쿠키 전송을 제어한다. |
| `Lax` | 조건에 따라 유연하게 쿠키를 보낸다. |
| `None` | 모든 요청에 쿠키를 보낸다. CSRF에 취약 |

### SameSite=None이 필요한 경우

결제 서비스 연동, 외부 인증(SSO), 광고 트래킹처럼 다른 도메인이 iframe이나 서버 간 통신으로 쿠키를 공유해야 하는 서비스가 있다. 그런 경우를 위한 예외다.

**반드시 `Secure` 속성을 함께 명시해야 한다.** 즉, HTTPS 암호화 통신에서만 가능하다.

### 브라우저마다 SameSite의 기본값이 다를 수 있다.

그래서 **속성 값을 명시적으로 설정해야 한다.** 기본값에 의존하면 브라우저에 따라 방어가 되지 않는다.

## 클릭재킹

사용자의 클릭 이벤트를 납치해 의도하지 않은 액션을 수행하게 하는 공격. iframe 위에 투명한 레이어를 올려서 공격한다.

변종으로 라이크재킹, 커서재킹 등이 있다.

### 전통적인 방어 — X-Frame-Options 헤더

```
X-Frame-Options: DENY
X-Frame-Options: SAMEORIGIN
```

Express는 helmet 미들웨어로 설정할 수 있다. Java는 Spring Security, 그 외 Nginx나 Apache 설정으로도 가능하다.

> `ALLOW-FROM` 값은 폐기되어 현대 브라우저에서 지원하지 않는다. 사실상 `DENY`와 `SAMEORIGIN` 둘뿐이다.

### 현대적인 방어 — CSP의 frame-ancestors

CSP 헤더에 설정한다. `'none'`, `'self'`, 화이트리스트를 지정할 수 있다.

```
Content-Security-Policy: frame-ancestors 'none'
Content-Security-Policy: frame-ancestors 'self' https://*.example.com
```

여러 출처와 와일드카드를 쓸 수 있어 `X-Frame-Options`보다 유연하다. 

### 비교와 우선순위

`frame-ancestors`를 주 정책으로 쓰고, `X-Frame-Options`는 구형 브라우저용 예비책으로 함께 둔다.

**CSP를 지원하는 브라우저는 `frame-ancestors`를 따르고 `X-Frame-Options`를 무시한다.**

## LocalStorage vs SessionStorage vs Cookie

| | LocalStorage | SessionStorage | Cookie |
| --- | --- | --- | --- |
| XSS 방어 | 취약 | 취약 | 강력 (`HttpOnly`) |
| CSRF 방어 | 해당 없음 | 해당 없음 | 강력 (`SameSite`) |
| 생명주기 | 사용자가 지울 때까지 | 탭·창이 닫힐 때까지 | 서버가 지정한 만료일까지 |
| 편의성 | 매우 높음 | 매우 높음 | 낮음 |
| 용도 | 민감하지 않은 데이터 (UI 테마, 캐시) | 민감하지 않은 임시 데이터 (폼 입력) | 인증 토큰 등 민감한 데이터 |

**민감한 데이터에는 쿠키를 쓴다.** `HttpOnly`, `Secure`, `SameSite` 속성 때문이다.

LocalStorage는 편리한 만큼 보안에 취약하다. **XSS 취약점이 하나라도 발견되면 전부 털린다.** 보안 저장소가 아니라는 것을 명심해야 한다.

> CSRF 방어가 "해당 없음"인 이유는 LocalStorage의 토큰이 **자동으로 전송되지 않기 때문**이다.
> CSRF는 쿠키의 자동 전송을 이용하는 공격이라, 헤더에 직접 담아 보내는 방식에는 성립하지 않는다.

## 쿠키 보안 속성

| 속성 | 역할 |
| --- | --- |
| `HttpOnly` | JavaScript가 쿠키를 읽지 못하게 한다. `document.cookie`로 조회되지 않는다 |
| `Secure` | HTTPS 통신에서만 쿠키를 전송한다 |
| `SameSite` | 크로스사이트 요청에 쿠키를 보내지 않는다 |

`HttpOnly`는 **XSS를 막는 최후의 방어선**이다. 스크립트가 실행되더라도 토큰을 읽어갈 수 없다.

> **다만 완전한 방어는 아니다.** `HttpOnly`는 토큰을 *읽는* 것만 막는다.
> XSS가 성공하면 공격자는 토큰을 훔치지 못해도, 피해자 브라우저에서 **인증된 요청을 그대로 보낼 수 있다.**
> 쿠키는 자동으로 첨부되기 때문이다.

> **`SameSite`는 같은 사이트에서 시작됐는지**를 기준으로 판단한다. 값은 `Strict`, `Lax`, `None` 세 가지다.

## Access Token과 Refresh Token

유효기간이 짧은 Access Token은 Refresh Token 전략과 함께 쓴다.

- **Access Token** — 짧은 유효기간. 탈취돼도 피해 기간이 제한된다.
- **Refresh Token** — Access Token을 재발급하는 엔드포인트에만 사용한다.

사용자가 모르게 백그라운드에서 처리되므로 끊김 없는 로그인 경험이 가능하다.

## API 키를 프런트엔드에 두지 말 것

- `.env` 파일에 보관해도 **깃허브에 올라가지 않을 뿐** 보안 문제가 해결되지는 않는다.
- 환경 변수, 난독화, 웹팩으로 모듈 분해 무엇을 하든 **결국 브라우저에서 평문으로 전달된다.**

**유출되면**

- 과금 폭탄
- 서비스 어뷰징
- 데이터 유출·변조

### 대안 — BFF (Backend For Frontend)

API 키를 백엔드에 두고, 프런트엔드는 그 서버를 통해 간접 요청한다.

서버 구축 비용과 복잡성이 따라온다.

## OAuth 2.0과 OIDC

| | 중점 |
| --- | --- |
| **OAuth 2.0** | API 접근 **권한**을 얻는 것 |
| **OIDC** (OpenID Connect) | 사용자의 **신원**을 확인하는 것. OAuth 2.0 기반 |

**OAuth 2.0**은 비밀번호를 알려주지 않고 권한만 위임하는 방식이다. 우리의 앱은 사용자의 구글 비밀번호를 알 필요가 없고, 사용자가 허락한 제한된 권한만 위임받아 자원에 접근한다.

**OIDC**는 여기에 사용자 정보를 담는 계층을 얹은 것이다.

### Authorization Code란

**Access Token으로 교환하기 위한 짧은 유효기간의 임시 코드다.**

```
1. 사용자가 "구글로 로그인" 클릭
2. 구글 인가 페이지로 이동 → 사용자가 동의
3. 구글이 리다이렉트 → /callback?code=4/0Adeu5...
4. 백엔드가 code + Client Secret을 구글에 전송
5. 구글이 Access Token 반환
```

### 프런트엔드의 역할

1. 사용자를 인가 서버로 리다이렉트
2. 인가 서버가 보내주는 응답(Authorization Code) 수신
3. 그 코드를 백엔드로 전달 → 백엔드가 토큰으로 교환
4. 토큰으로 API 서버와 통신

## SPA를 위한 방어 — PKCE

**Proof Key for Code Exchange.**

SPA에는 Client Secret을 둘 수 없다. 클라이언트 환경(브라우저)에서 민감한 정보를 노출시키는건 위험하기 때문이다. 결국, Client Secret 없이 진행할 수 밖에 없는데 이 경우에는 보안에 구멍이 생긴다. Authorization Code를 가로챈 공격자가 **Client Secret 없이 바로 토큰을 받을 수 있다.** 이것이 **인가 코드 가로채기 공격**이다.

PKCE는 Client Secret을 대신해 **code_verifier와 code_challenge**라는 한 쌍의 비밀 코드를 사용한다.

```
1. 클라이언트가 code_verifier 생성
   _vCf8iuj5LKqzHVs_njtOyfe3QNnjWoNXat4n9TuNsA

2. SHA-256 해시 → code_challenge
   6vrnTFqWNSbpKpaZ_vfuQ_MoA_ptYWg77qp6PtCljcc
   ↑ 인가 요청에는 이것만 보낸다

3. 토큰 교환 시 code + code_verifier를 함께 전송
   서버: SHA256(받은 verifier) === 저장된 challenge ?
```

`code`를 가로채도 비밀리에 생성했던 `code_verifier` 원본 값을 알 수 없다. 설령 이 값이 노출되더라도 일회성 값이어서 다음 인증 시도에는 아무런 영향을 줄 수 없다.

**PKCE를 지원한다면 반드시 활성화한다.**

## Refresh Token 전략과 Silent Refresh

### 보안 vs 사용자 경험

- 탈취를 대비하려면 Access Token을 5분으로 두고 싶다
- 5분마다 로그인이 풀리면 사용자 경험을 해친다

**해결책이 Refresh Token 전략이다.**

| | 유효기간 | 보관 |
| --- | --- | --- |
| Access Token | 짧게 (15분~1시간) | 쿠키 (`HttpOnly`) |
| Refresh Token | 길게 (7일~30일) | 쿠키 (`HttpOnly`, `Secure`, `SameSite`) |

### Silent Refresh 흐름

```
Access Token 만료
      ↓
API 요청 → 401 응답
      ↓
클라이언트가 401을 가로채 /refresh 엔드포인트로 요청 (Refresh Token 동봉)
      ↓
서버가 검증 후 새 Access Token 발급
      ↓
원래 요청 재시도
```

**사용자는 이 과정을 알지 못하므로 끊김 없이 사용할 수 있다.**

## Refresh Token이 탈취되면

공격자가 계속 새로운 Access Token을 발급받을 수 있다.

| 대처 | 내용 |
| --- | --- |
| 쿠키 필수 | `HttpOnly`로 두어 JavaScript가 읽지 못하게 한다 |
| Refresh Token 회전 | 사용할 때마다 새 Refresh Token을 발급하고 이전 것을 폐기한다 |
| 재발급 엔드포인트 보안 | 비정상적으로 짧은 간격의 요청을 감지해 차단(Rate Limiting) |
| 자동 로그아웃 감지 | 클라이언트 토큰만 지우지 말고, 서버에 명시적 요청(`/api/logout`)을 보내 Refresh Token을 삭제하거나 무효 처리한다 |

마지막 항목이 중요하다. **클라이언트에서만 지우면 서버는 그 토큰을 여전히 유효하다고 본다.** 공격자가 이미 복사해뒀다면 그대로 쓸 수 있다.

## 안전한 로그아웃

- **브라우저에서 인증 정보를 제거하는 것은 반쪽짜리다.**
- 서버에서도 세션 무효화가 처리되어야 한다.
- 순서는 **서버 처리 후 클라이언트 처리**다.

### 방법

| 방식 | 내용 |
| --- | --- |
| Refresh Token 기반 무효화 | 가장 일반적인 Stateless 방식 |
| 세션 저장소 기반 무효화 | Stateful 방식 |

**유령처럼 떠도는 세션을 조심하자.**

## CSP (Content Security Policy)

브라우저에게 우리 웹사이트에서 로드하고 실행할 수 있는 모든 콘텐츠(스크립트, 스타일, 이미지, 폰트 등)의 **출처를 명시한 허용 목록**을 제공하는 보안 메커니즘.

### 브라우저에게 분별력을 부여한다

- 페이지에 삽입된 악성 스크립트 차단
- 악성 이미지 로더 차단
- **CSP를 적용하면 인라인 코드 실행이 기본적으로 금지된다**
- 데이터 유출 시도 차단

> CSP가 없으면 인라인 코드는 그냥 실행된다. 금지는 CSP를 적용했을 때의 기본 동작이다.

### 단점

- 설정의 복잡성
- 인라인 코드 제약
- 잘못된 설정의 위험

### 적용 가이드

1. **정찰 및 보고** — `report-only` + `default-src 'none'`
2. **정책 초안 작성 및 정제** — `report-only` + 정책 초안
3. **강제 적용** — `enforce`

## 인라인 스크립트를 안전하게 허용하기

`'unsafe-inline'`은 무작정 허용하는 것이라 위험하다. 대안이 nonce와 hash다.

### nonce (number used once)

매번 페이지가 요청될 때마다 서버가 생성하는 **예측 불가능한 임의의 문자열**.

| | 내용 |
| --- | --- |
| 장점 | 구현이 비교적 직관적 |
| | 동적으로 변하는 스크립트에 적용하기 쉬움 |
| | SSR과 궁합이 좋음 |
| 단점 | 매 요청마다 nonce를 생성하고 HTML에 주입하는 서버측 로직 필요 |
| | 아주 교묘한 공격(HTML 주입 취약점으로 nonce 탈취)에 취약할 수 있으나 매우 드물다 |

> 명세는 스크립트가 `elem.nonce`로 nonce에 접근하는 것을 의도적으로 허용한다.
> 그래서 이미 실행 중인 스크립트가 nonce를 읽어 다른 스크립트를 로드할 수 있다.
> `getAttribute('nonce')`는 차단되지만 `elem.nonce`는 열려 있다.

### hash

인라인 스크립트 **내용 자체로 고유한 지문을 만드는 방식**.

| | 내용 |
| --- | --- |
| 장점 | 매번 동적으로 값을 생성할 필요 없음 |
| | 정적인 CSP 헤더를 쓸 수 있어 캐싱에 유리하고 구현이 더 간단 |
| | SSG 환경에 적합 |
| 단점 | 스크립트 내용이 조금이라도 바뀌면 해시가 달라진다. CSP 헤더를 매번 다시 계산해야 함 |
| | 동적 생성 스크립트에는 적용이 거의 불가능 |

## strict-dynamic

`script-src` 목록이 길어져서 관리하기 어려워지는 문제를 해결한다.

| | 판단 기준 |
| --- | --- |
| 기존 CSP | **어디서 왔는가** (출처 기반 정적 허용 목록) |
| `strict-dynamic` | **누가 만들었는가** (신뢰 전파 기반 동적 방식) |

이미 신뢰받은 스크립트(nonce나 hash로 검증된 것)가 동적으로 생성해 DOM에 추가하는 `<script>` 태그는 **출처와 무관하게 자동으로 신뢰**되어 실행된다.

### 주의사항

**1. nonce 또는 hash와의 조합이 필수다**

`strict-dynamic` 단독으로는 신뢰의 출발점이 없다.

**2. 출처 기반 허용 목록이 무시된다**

> **브라우저 차이가 아니라 명세 동작이다.** CSP Level 3에서 `strict-dynamic`이 있으면
> host-source, scheme-source는 물론 **`'self'`와 `'unsafe-inline'`까지 무시된다.**
>
> ```
> script-src 'nonce-abc' 'strict-dynamic' https://cdn.example.com 'self'
> #                                       ↑ 이 둘은 무시됨
> ```
>
> `'self'`가 키워드라서 살아남을 거라 오해하기 쉽다. 실제로는 무시된다.
> 살아남는 것은 nonce, hash, `'strict-dynamic'`, `'unsafe-eval'`,
> `'wasm-unsafe-eval'`, `'unsafe-hashes'`, `'report-sample'`, `'none'` 뿐이다.

**3. DOM 기반 XSS 위험**

루트 스크립트 자체의 보안이 중요해진다. `innerHTML` 같은 위험한 API를 피하고 DOMPurify를 쓴다.

**루트 스크립트가 뚫리면 신뢰가 그대로 전파된다.** 출처 검사가 없으니 어디서든 스크립트를 불러올 수 있다.

### 하위 호환 처리

구형 브라우저는 `strict-dynamic`을 이해하지 못해 무시한다. 그래서 안전망으로 함께 쓸 수 있다.

```
script-src 'nonce-rAnd0m' 'strict-dynamic' https: 'self'
```

현대 브라우저는 nonce와 `strict-dynamic`만 보고, 구형 브라우저는 `https:`와 `'self'`로 동작한다.

> 실무에서 흔한 오해가 있다. `'unsafe-inline'`을 추가해서 깨진 위젯을 "고치려" 했는데
> 아무 변화가 없어 CSP가 동작하지 않는다고 결론 내리는 경우다. **CSP는 정상 동작 중이고,
> nonce가 없는 스크립트라 차단된 것이다.**

