### CSS는 왜 렌더링을 블로킹하는가?

- 사용자 경험(FOUC)을 위해 CSSOM 구성이 완료될 때까지 렌더링을 지연시킨다
- `<head>` 내의 모든 stylesheet는 기본적으로 렌더 블로킹

> 예외: `media` 조건이 현재 환경과 맞지 않는 스타일시트는 렌더 블로킹이 아니다(가장 낮은 우선순위로 다운로드). 아래 "미디어 쿼리를 활용한 조건부 로딩"이 이 원리다.

### 자바스크립트는 언제 렌더링을 블로킹하는가?

- async나 defer 속성이 없는 동기 스크립트는 HTML 파싱을 중단시키고 렌더링을 블로킹한다.

> 실행 확인(Chromium): body 끝의 동기 스크립트가 다운로드 중이어도, 그 위에 이미 파싱된 콘텐츠는 먼저 그려졌다. `<head>`의 동기 스크립트는 파싱된 본문이 없으므로 첫 화면 전체를 막는다.

### 크리티컬 렌더링 패스

브라우저가 HTML, CSS, 자바스크립트를 받아서 화면에 픽셀을 그리기까지의 전 과정

1. HTML 파싱 → DOM 트리 구성
2. CSS 파싱 → CSSOM 트리 구성
3. DOM + CSSOM → 렌더 트리 생성
4. 레이아웃 계산
5. 페인트

중요한 것은 크리티컬 렌더링 패스에 포함되는 리소스를 최소화하는 것

#### 실무에서 렌더 블로킹 리소스 확인하기

- 라이트하우스
- Performance 탭

### 크리티컬 CSS 추출과 인라인화

핵심은 초기 화면에 필요한 최소한의 CSS만 동기적으로 로드하고, 나머지는 나중에 로드하는 것

#### 크리티컬 CSS란 무엇이고 왜 필요한가?

첫 화면에 보이는 콘텐츠를 렌더링하는 데 필요한 최소한의 CSS(보이는 영역만 우선 렌더링)

핵심은 네트워크 왕복 시간(RTT) 제거

인라인 style 태그로 HTML과 함께 파싱하여 추가 네트워크 요청을 생략하고, 나머지 CSS는 프리로드와 onload 핸들러를 사용해 비동기로 로드. `<noscript>`는 자바스크립트가 비활성화된 환경을 위한 폴백.

```html
<head>
  <style>/* 크리티컬 CSS */</style>
  <link rel="preload" href="/main.css" as="style" onload="this.onload=null; this.rel='stylesheet'">
  <noscript><link rel="stylesheet" href="/main.css"></noscript>
</head>
```

- TCP 초기 혼잡 윈도우와 약 14KB(14,600바이트) 제한
    - 정확히는 14,600바이트(약 14.26KB)
    - 크리티컬 CSS만이 아니라 HTML 문서 전체(가장 중요)
    - 압축 후 크기가 기준(Gzip 혹은 브로틀리)
    - 모바일 우선으로 측정(모바일의 첫 화면에 보이는 콘텐츠가 좁음)

> 14,600바이트 = 초기 혼잡 윈도우 10세그먼트 × 1,460바이트. TLS·헤더 오버헤드도 있어서 정확한 한계라기보다 경험칙이다.

#### 크리티컬 CSS 식별하기

- 개발자 도구 Coverage 기능
- 자동화 도구로 크리티컬 CSS 추출
    - critical
    - penthouse
    - beasties

#### 크리티컬 CSS 인라인 구현과 비동기 로딩

HTML에 인라인으로 삽입하고 나머지 CSS를 비동기로 로드

- 크리티컬 CSS는 반드시 14KB 이하로 유지
- FOUC를 방지하려면 크리티컬 CSS에 레이아웃과 폰트 스타일 포함
- 비동기 CSS 로딩 중 스타일이 바뀌면 CLS가 발생할 수 있으므로 주의

### 미디어 쿼리를 활용한 조건부 로딩

현재 사용자 환경에 불필요한 CSS는 미디어 쿼리로 분리해 렌더 블로킹을 방지하고 비동기로 로드

- link 태그에 미디어 속성 추가
- 주요 미디어 타입과 쿼리
    - 프린트 CSS 분리
    - 다크모드 CSS 조건부 로딩
    - 화면 방향별 CSS(특정 방향에만 존재하는 대량의 전용 스타일이 있을 때)
    - 뷰포트 크기별 CSS(주의 필요: 각 디바이스에서만 사용되는 대량의 특화된 스타일 고려)
    - 애니메이션 민감성(애니메이션에 불편함을 느끼는 사용자에게 활성/비활성 기능을 제공할 때)
    - 입력 방식 감지(hover, pointer)
    - 고해상도 디스플레이(고 DPI)

```html
<link rel="stylesheet" href="/print.css" media="print">
<link rel="stylesheet" href="/dark.css" media="(prefers-color-scheme: dark)">
<link rel="stylesheet" href="/landscape.css" media="(orientation: landscape)">
<link rel="stylesheet" href="/motion.css" media="(prefers-reduced-motion: no-preference)">
<link rel="stylesheet" href="/hover.css" media="(hover: hover) and (pointer: fine)">
<link rel="stylesheet" href="/hidpi.css" media="(min-resolution: 2dppx)">
```

### 성능 개선 효과 측정

- 이론적인 계산
- 코드로 렌더 블로킹 상태 확인
    1. 모든 스타일시트 수집
    2. 미디어 쿼리 평가
    3. 블로킹 여부 판단
    4. 결과 출력

### 실무 적용 팁과 주의사항

- media 속성은 다운로드를 막지 않는다(완전히 사용하지 않는 CSS는 HTML에서 제거)
- 미디어 쿼리 조건이 변경되면 즉시 적용
- 크리티컬 CSS와 함께 사용
- 복잡한 미디어 쿼리는 피하라(브라우저 평가 비용 증가)
- 폴백 고려(오래된 브라우저는 일부 미디어 쿼리를 지원하지 않을 수 있음. 기본 CSS를 먼저 로드 후 향상된 기능은 미디어 쿼리로 추가)

> media 조건이 맞지 않는 CSS도 가장 낮은 우선순위로 다운로드는 된다. 그래서 안 쓰는 CSS는 숨기지 말고 지워야 한다.

### 정리

렌더링 블로킹 리소스 최적화 핵심은 크리티컬 렌더링 패스에 포함되는 리소스를 최소화

### 체크리스트

- 렌더 블로킹 리소스 진단
    - 라이트하우스
    - Performance 탭
    - link 태그에 media 속성 확인
    - head 태그에 async/defer 없는 동기 스크립트가 있는지 확인
    - 현재 렌더 블로킹 CSS의 총 크기(100KB 이하 권장)
- 크리티컬 CSS 구현
    - 첫 화면에 보이는 콘텐츠 요소를 정확히 식별
    - 크리티컬 CSS가 14,600바이트 이하인지 확인
    - HTML 문서 전체 크기가 14,600바이트 이하인지 확인
    - 크리티컬 CSS를 `<style>` 태그로 `<head>` 최상단에 인라인
    - 나머지 CSS를 프리로드 + onload로 비동기 로드
    - `<noscript>` 폴백 추가
    - 모바일, 데스크톱 뷰포트 모두에서 첫 화면에 보이는 콘텐츠 테스트
    - FOUC 발생 여부 확인
- 미디어 쿼리 최적화
    - 프린터 CSS
    - 다크모드 CSS
    - 애니메이션 CSS
    - hover 효과 CSS
    - 디바이스별 전용 CSS가 있다면 미디어 쿼리로 분리
    - 브라우저 콘솔에서 미디어 쿼리 분석 함수로 블로킹 상태 확인
    - 사용하지 않는 CSS는 HTML에서 제거(media로 숨기지 않기)
- 자동화 도구 활용
    - critical, beasties, penthouse 등
    - 빌드 프로세스에 크리티컬 CSS 생성 자동화
    - 페이지 타입별로 다른 크리티컬 CSS 생성(홈, 목록, 상세 등)
    - CI/CD 파이프라인에 크리티컬 CSS 생성 단계 추가
    - 디자인 변경 시 자동으로 크리티컬 CSS 재생성 확인
- 성능 측정 및 검증
    - FCP 개선 측정(최소 200~500ms 목표)
    - LCP 개선 여부 확인
    - Slow 4G/Regular 4G 네트워크 조건에서 테스트
    - 라이트 모드, 다크 모드 양쪽에서 테스트
    - 프린트 미리보기에서 프린트 CSS 적용 확인
    - 실제 사용자 환경(RUM)에서 FCP/LCP 데이터 수집
    - PerformanceObserver API로 paint 이벤트 모니터링

> 수치(100KB, 200~500ms)는 출처 없는 경험치다.

```js
// paint 이벤트 모니터링 예시
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, entry.startTime); // first-paint, first-contentful-paint
  }
}).observe({ type: 'paint', buffered: true });
```

## 폴리필은 필요한 경우에만 로드

필요하지 않은 폴리필은 실행(파싱, 컴파일)과 용량을 차지하므로 필요한 브라우저에만 보낸다

### 가능한 타깃 브라우저를 최소한으로

- browserslist 설정. 브라우저 점유율은 계속 변하므로 분기마다 재검토 후 업데이트
- 크롬, 엣지는 에버그린 브라우저이므로 사용자 대부분은 최신 몇 개 버전을 사용

> 에버그린 브라우저: 사용자가 따로 설치하지 않아도 자동으로 최신 버전으로 업데이트되는 브라우저

#### 함수 메모

- `Object.groupBy`, `Map.groupBy`
- `Promise.withResolvers`
- `Array.fromAsync`
- `Array.prototype.toSorted`
- `Array.prototype.findLast`
- `Object.hasOwn`
- `Set.prototype.union`

> ✅ 모두 Node 22에서 지원 확인. core-js의 `actual/` 경로에 폴리필이 있다(예: `core-js/actual/object/group-by`).

### 코드에서 사용하는 기능도 폴리필 크기를 결정

타깃 브라우저가 확실히 지원하는 기능만 사용하거나, 폴리필 크기를 감수하고 최신 기능을 사용할지 선택해야 한다.

Can I use, eslint-plugin-compat으로 검증한다.

### 조건부 폴리필 로딩

런타임에 브라우저가 특정 기능을 지원하는지 확인하고 필요한 경우에만 폴리필을 로드하는 전략

- 에버그린 브라우저 사용자가 대다수이므로 매우 효과적인 전략
- 폴리필을 동적으로 로드하는 로직을 작성 필요

#### 기능 감지로 필요한 경우만 로드

특정 기능을 지원하는지 런타임에 확인하고, 지원하지 않을 때만 폴리필 로드

```js
const polyfills = [];
if (!Object.groupBy) polyfills.push(import('core-js/actual/object/group-by'));
if (!Promise.withResolvers) polyfills.push(import('core-js/actual/promise/with-resolvers'));
await Promise.all(polyfills);
// 이후 메인 애플리케이션 실행
```

#### 스크립트 로딩 순서와 성능 영향

런타임으로 로딩하다 보니 실행 순서가 중요.

폴리필을 로드하는 코드는 메인 애플리케이션보다 먼저 실행돼야 한다.

자바스크립트로 조건부 프리로드를 구현해 필요한 브라우저에서만 미리 폴리필을 다운로드한다.

실무에서는 실제 사용자 데이터를 기반으로 트레이드오프를 측정하고 판단

### 자체 호스팅 폴리필 번들 구성하기

- Polyfill.io 같은 CDN 서비스는 보안 사고 이후 권장하지 않는다.
- core-js를 임포트해서 필요한 기능만 포함하는 폴리필 파일을 만든다.
- 빌드 도구 설정에서 이 폴리필 파일들을 청크로 분리해 필요할 때만 로드

> Polyfill.io 사고: 2024년 도메인이 다른 업체로 넘어간 뒤, 이 CDN을 쓰던 사이트들에 악성 코드가 주입된 공급망 공격(일반 지식, 미확인).

#### 함수 메모

- `Promise.allSettled`
- `String.prototype.replaceAll`

### 런타임 조건부 로딩

#### 장점

- 최신 브라우저에서 완벽한 최적화
- 브라우저별 정확한 최적화
- 유연한 업데이트
- 점진적 적용

#### 단점

- 레거시 브라우저에서 추가 지연
- 기능 감지 오버헤드
- 에러 핸들링 필요
- 수동 관리 부담

### 빌드타임 자동화

#### 장점

- 완전 자동화
- 추가 네트워크 요청 없음
- 예측 가능한 동작
- 생태계 지원

#### 단점

- 최신 브라우저 낭비
- 단일 번들의 한계
- 타깃 설정의 어려움
- 배포 필요

### 실무 의사결정 가이드

#### 런타임 조건부 로딩을 선택하는 경우

- 최신 브라우저 사용자가 대다수(90% 이상)
- 초기 번들 크기가 핵심 지표(SPA나 모바일 웹에서 LCP, TTI 같은 초기 로딩 성능이 핵심)
- 레거시 사용자의 약간의 지연 감수 가능
- 동적 폴리필 관리가 필요

#### 빌드타임 자동화를 선택하는 경우

- 레거시 브라우저 비중이 높음(20% 이상)
- 네트워크가 불안정한 환경(추가 네트워크 요청인 경우)
- 안정성과 예측 가능성 우선
- 팀의 빌드 도구 숙련도가 높음

> 수치(90%, 20%)는 출처 없는 경험치다.

### 하이브리드 전략: 두 방식의 조합

기본적으로는 빌드타임 자동화로 안정성을 확보하고 매우 최신 기능은 런타임에 조건부로 로드하는 방식

### 측정과 모니터링이 결정의 근거

- 실제 사용자 데이터를 기반으로 판단
- 추측하지 말고 측정하라

### core-js와 폴리필 최적화

- `@babel/preset-env`의 `useBuiltIns`: 타깃 브라우저에 필요한 폴리필을 자동 결정
- core-js 버전 명시: 명시하지 않으면 바벨은 core-js 2를 사용한다(3이 최신 버전)
- 폴리필로 구현 불가능한 기능들
    - Proxy
    - WeakMap/WeakSet
    - Symbol
    - Private class fields

> ✅ Babel 7에서 확인: `corejs` 미지정 시 경고와 함께 core-js 2.x를 가정한다.
> ⚠️ Babel 8에서는 `useBuiltIns` 옵션이 제거됐다. 대신 `babel-plugin-polyfill-corejs3`(`method: 'usage-global'`)를 쓴다(실행 확인).
> ⚠️ 실행 확인: WeakMap/WeakSet, Symbol은 core-js에 폴리필이 있다(Symbol은 완전하지 않음). Private class fields는 폴리필이 아니라 Babel 트랜스파일로 지원된다(WeakMap 기반 코드로 변환). 폴리필이 정말 불가능한 건 이 중 Proxy다.

```js
// Babel 8: babel.config.js
export default {
  presets: [['@babel/preset-env', { targets: '> 0.5%, last 2 versions, not dead' }]],
  plugins: [['polyfill-corejs3', { method: 'usage-global', version: '3.51' }]],
};
```

### 정리

핵심은 모든 브라우저를 위한 하나의 번들이라는 사고방식에서 벗어나는 것

### 체크리스트

#### browserslist 설정 확인

- [ ] `package.json` 또는 `.browserslistrc`에 타깃 브라우저 정의
- [ ] `npx browserslist`로 실제 타깃 목록 확인
- [ ] 지원을 중단할 레거시 브라우저(IE11 등) 검토
- [ ] 실제 사용자 데이터(구글 애널리틱스, 서버 로그)로 타깃 재평가
- [ ] `> 0.5%, last 2 versions, not dead` 같은 쿼리로 현대 브라우저 위주 설정

#### 바벨 설정 최적화

- [ ] `@babel/preset-env` 설치·적용
- [ ] `useBuiltIns: 'usage'`로 실제 사용한 기능만 폴리필
- [ ] core-js 버전 명시(`corejs: 3`)
- [ ] `targets`가 browserslist와 일치하는지 확인
- [ ] 번들 분석 도구로 폴리필 크기 측정(webpack-bundle-analyzer, source-map-explorer)

> Babel 7 기준. Babel 8이면 `useBuiltIns`·`corejs` 대신 `babel-plugin-polyfill-corejs3` 설정을 확인한다.

#### 조건부 폴리필 로딩

- [ ] 런타임 기능 감지 구현(`Object.groupBy`, `Array.fromAsync` 등)
- [ ] 동적 `import()`로 폴리필 지연 로딩
- [ ] 자체 호스팅 폴리필 번들 준비(외부 CDN 의존 제거)
- [ ] 폴리필 로딩 실패 시 폴백 전략
- [ ] 개발 환경에서 폴리필 로딩 시뮬레이션 테스트

#### 지속적 관리

- [ ] 월 1회 browserslist DB 업데이트(`npx update-browserslist-db`)
- [ ] 분기별 타깃 브라우저 재평가
- [ ] core-js, `@babel/preset-env` 최신 버전 유지
- [ ] 새 표준 기능의 브라우저 지원 추적(caniuse.com)
- [ ] CI/CD에서 폴리필 크기 변화 모니터링

## 트리 셰이킹보다 불필요한 리소스 자체를 없애는 것이 우선

### 크롬 Coverage로 사용되지 않는 코드 비율 측정

- 초기 로드 시점에는 사용되지 않지만 사용자가 특정 기능을 사용할 때 필요한 코드도 미사용 코드로 표시
    - ⇒ 이 코드를 동적 분리할 수 있는가, 이 코드가 이 페이지를 렌더링하는 데 정말로 필요한 코드인가 판단
- 실시간 분석이 가능
    - ⇒ 라우트별, 기능별 코드 사용 패턴을 파악하고, 코드 스플리팅 전략을 수립 가능

### 웹팩 번들 분석기로 번들 구성 파악하기

다음과 같은 문제 발견 가능

- 예상보다 큰 라이브러리
- 중복된 패키지
- 사용하지 않는 라이브러리의 전체 코드 포함

### 난독화된 번들에서 라이브러리 식별하기

- AI에게 물어보기
- 소스맵 파일 확인
    - 방법 1: 소스 파일 확인(Network 탭 - Response 탭에서 맨 마지막 줄 주석 확인)
    - 방법 2: 직접 URL 접근
- 전역 객체로 라이브러리 확인

원본 소스코드까지 복구할 수 있지만 프로덕션 환경에서는 보안 문제가 될 수 있어(비즈니스 로직, API 엔드포인트, 내부 구조 노출) 프로덕션 빌드 시 소스맵 제거

> 맨 마지막 줄 주석: `//# sourceMappingURL=main.js.map` 형태로 소스맵 위치가 적혀 있다.
> 실무에서는 소스맵을 만들되 공개하지 않고 에러 추적 도구(Sentry 등)에만 올리는 방식도 많이 쓴다.

### 트리 셰이킹이 제대로 작동하지 않는 이유

#### CommonJS는 트리 셰이킹할 수 없다

- 파일 확장자(mjs) 확인
- package.json `type`, `module`, `exports` 필드 확인
- 라이브러리 개발자가 잘못 설정할 수도 있어 확실한 방법은 번들 분석 도구를 사용하거나 실제로 임포트해서 트리 셰이킹이 작동하는지 확인한다.
- 번들러 설정에서 ESModule을 우선하도록 설정 가능

> ✅ esbuild 실행 확인: ESM 라이브러리는 안 쓰는 함수가 제거됐고, CommonJS 라이브러리는 남았다.
> 웹팩 5는 CommonJS도 일부 트리 셰이킹을 지원한다고 알려져 있다(미확인).

#### 사이드 이펙트가 있으면 제거할 수 없다

- 콘솔 출력, 전역 변수 수정, 프로토타입 수정, CSS 파일 로드 등
- 번들러는 사이드 이펙트 유무를 판단하기 어렵기 때문에 제거할 수 없다.
- 모듈 임포트 시 바로 실행되는 코드는 함수 안으로 옮겨 명시적으로 호출되도록 수정
- 라이브러리의 진입점에 CSS를 임포트하면 해당 라이브러리의 어떤 함수 하나만 사용하더라도 모든 CSS가 번들에 포함된다. 그래서 CSS 임포트를 실제로 스타일이 필요한 컴포넌트 레벨로 옮겨야 한다.
- 라이브러리를 개발한다면 package.json에 `sideEffects` 필드 명시

> ✅ esbuild 실행 확인: 사이드 이펙트 파일은 기본으로 남고, `"sideEffects": false`를 적으면 제거됐다.
> ⚠️ `false`로 적으면 실제 사이드 이펙트가 있는 파일까지 지워진다. CSS가 있다면 `"sideEffects": ["*.css"]`처럼 예외를 적는다.

```json
{
  "name": "my-lib",
  "type": "module",
  "exports": {
    ".": { "import": "./dist/index.js" }
  },
  "sideEffects": ["*.css"]
}
```

### 동적 참조는 정적 분석이 불가능하다

트리 셰이킹은 정적 분석에 의존한다(빌드 타임에 어떤 코드가 사용되는지 확정)

- 동적 프로퍼티 접근, 계산된 프로퍼티명, 클래스의 메서드 이름
- 조건부 require/import(경로가 변수로 결정되는 경우)

동적 참조를 해결하는 확실한 방법은 정적 맵으로 변환하는 것이다. 모든 가능한 값을 명시적으로 임포트하고 객체 맵으로 관리한다.

```js
const loaders = {
  ko: () => import('./locales/ko.js'),
  en: () => import('./locales/en.js'),
};
const messages = (await loaders[lang]()).default;
```

#### 동적 임포트를 완전히 제거할 수 없다면 최소한 범위를 제한한다

- 다국어 파일 로딩처럼 파일 개수가 많은 경우 명시적 분기로 어떤 파일들이 로드될 수 있는지 알려준다.
- 허용 목록 검증만으로는 부족하다. 검증을 통과하더라도 여전히 모든 파일이 번들에 포함된다.
- 실전에서는 라이브러리 선택 시점에 고려한다.(동적 로딩이 많아 트리 셰이킹이 어려운지, 정적 임포트를 권장해서 트리 셰이킹이 잘 작동하는지)

> ✅ esbuild 실행 확인: `if (!allowed.includes(lang))` 검사 후 `` import(`./locales/${lang}.js`) ``를 쓰면, 허용 목록이 ko·en뿐이어도 폴더의 4개 파일이 전부 번들에 들어갔다. 검사는 실행할 때 동작하고, 번들러는 빌드할 때 경로 모양만 보기 때문이다. 정적 맵으로 바꾸자 ko·en만 남았다.

### 배럴 엑스포트가 너무 깊으면 번들러가 분석을 포기한다

배럴 엑스포트: 여러 모듈을 하나의 진입점으로 모아서 다시 엑스포트하는 패턴.

중첩이 깊어지면 번들러가 정적 분석을 포기하고 모든 코드를 번들에 포함시킨다.

- 해결 방법은 배럴 엑스포트를 사용하지 않고 직접 임포트한다.
- 수정하기 어렵다면 Next의 `optimizePackageImports` 같은 옵션을 찾아본다.
- 라이브러리를 개발하고 있다면 배럴 엑스포트를 유지하면서도 트리 셰이킹을 개선할 방법은 package.json의 `exports` 필드로 명시적 진입점을 제공하는 것이다.
- 모노레포 환경에서는 소스코드를 직접 참조하면 배럴 엑스포트 문제가 그대로 전달될 수 있어 주의가 필요하다. 내부 패키지도 빌드 과정을 거쳐서 최적화된 결과물을 제공할 수 있도록 main 필드를 `dist/index.js` 같은 빌드 결과물로 변경한다.

> ⚠️ esbuild 실행 확인: 4단계로 중첩한 배럴에서도 안 쓰는 함수는 제거됐다. 배럴 중간에 사이드 이펙트가 있는 모듈이 섞이면 그 코드가 번들에 남았다. 즉 문제는 "깊이"보다 사이드 이펙트와, 모듈을 많이 거치며 생기는 빌드·개발 서버 속도다(다른 번들러는 동작이 다를 수 있음).

```ts
// 배럴 경유
import { Button } from '@/components';
// 직접 임포트
import { Button } from '@/components/Button';
```

### 네이티브 API로 대체하거나 가벼운 대안을 선택

- axios → fetch
    - 대안 라이브러리: ky
- moment.js → Intl
    - 대안 라이브러리: dayjs 또는 date-fns
- lodash → 네이티브 배열/객체 메서드
    - 대안 라이브러리: es-toolkit
- qs, query-string → `URLSearchParams`
- uuid → `crypto.randomUUID()`
- classnames → 템플릿 리터럴
- date-fns → Intl API

> 완전히 같은 기능은 아니다(일반 지식).
> - fetch: 인터셉터·자동 JSON 변환이 없고, 404/500에서도 reject하지 않는다
> - `URLSearchParams`: 중첩 객체(`a[b]=1`) 미지원
> - `crypto.randomUUID()`: v4만 생성, 브라우저에서는 보안 컨텍스트(HTTPS)에서만 사용 가능
> - Intl: 날짜 표시(포맷)만 하고 날짜 계산은 못 한다
> - 템플릿 리터럴: 조건부 클래스가 많으면 `clsx` 같은 아주 작은 라이브러리가 더 읽기 쉽다

### 새 라이브러리를 설치하기 전에 확인

- 브라우저 네이티브 API로 대체 가능한가?
- ESModule을 지원하는가?
- 트리 셰이킹이 작동하는가?