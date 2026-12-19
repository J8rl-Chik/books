### 험블 객체 패턴을 사용해 지나치게 복잡한 코드 분할하기

지나치게 복잡한 코드(중요한 로직 + 많은 외부 의존성)는 그대로 테스트하기 어렵다. 이때 쓰는 방법이 **험블 객체 패턴**이다.

**험블 객체 패턴**

테스트하기 어려운 코드에서 **로직만 따로 떼어 내** 테스트하기 쉬운 클래스로 옮긴다. 원래 코드에는 외부 의존성과 연결하는 얇은 껍데기만 남긴다.

```
✕ 전                              ○ 후
┌──────────────────────┐          ┌──────────────┐     ┌──────────────┐
│ 비즈니스 로직          │          │ 험블 래퍼      │────▶│ 로직 클래스    │
│ + DB·메시지 버스 호출  │   ──▶    │ (DB, 메시지 버스│     │ (값만 받아     │
│ (테스트 어려움)        │          │  와 연결만)     │     │  결정, 테스트 쉬움)│
└──────────────────────┘          └──────────────┘     └──────────────┘
```

**험블 래퍼**

로직을 떼어 내고 남은 껍데기다. 외부 의존성과 로직을 연결하는 일만 하고, 스스로는 아무것도 결정하지 않는다. "험블(humble, 겸손한)"이라는 이름은 테스트할 필요가 없을 만큼 단순하다는 뜻이다.

> 코드를 **깊이**(복잡도·도메인 유의성)와 **너비**(협력자 수)로 보면 이해하기 쉽다.
> - 로직 클래스: 깊고 좁다 (복잡한 로직, 협력자 없음) → 단위 테스트
> - 험블 래퍼(컨트롤러): 얕고 넓다 (단순한 로직, 협력자 많음) → 통합 테스트로 간단히
> 코드는 깊거나 넓거나 둘 중 하나여야 하고, 둘 다면 안 된다.

험블 객체 패턴은 새로운 개념이 아니라, 이미 알려진 여러 원칙과 같은 아이디어다.

| 원칙·패턴 | 험블 객체 패턴과의 관계 |
| --- | --- |
| 함수형 아키텍처 | 함수형 코어 = 로직 클래스, 가변 셸 = 험블 래퍼 |
| 육각형 아키텍처 | 도메인 계층 = 로직 클래스, 애플리케이션 서비스 계층 = 험블 래퍼 |
| SRP | 비즈니스 로직과 오케스트레이션(조율)이라는 두 책임을 분리한다 |
| MVP, MVC 패턴 | 프레젠터·컨트롤러가 모델(로직)과 뷰(UI) 사이를 연결하는 험블 객체 역할을 한다 |
| DDD 집계 패턴 | 클래스들을 집계(묶음)로 모아 묶음 사이의 연결을 줄인다. 연결이 줄면 테스트할 협력자도 준다 |

> **오케스트레이션**: 여러 구성 요소를 정해진 순서대로 호출하고 결과를 이어 주는 조율 작업
> **집계(Aggregate)**: 함께 바뀌어야 하는 객체들을 하나로 묶은 단위. 바깥에서는 집계의 대표 객체를 통해서만 접근한다

## 가치 있는 단위 테스트를 위한 리팩터링하기

험블 객체 패턴을 실제 예제에 적용해 본다.

### 고객 관리 시스템 소개

**CRM**(Customer Relationship Management): 고객 정보를 관리하는 시스템이다.

**이메일 변경 유스케이스. 세 가지 비즈니스 규칙.**

1. 이메일이 회사 도메인이면 사용자를 **직원**, 아니면 **고객**으로 표시한다
2. 시스템은 회사의 **직원 수**를 관리한다. 사용자가 직원에서 고객으로, 또는 고객에서 직원으로 바뀌면 직원 수도 바뀐다
3. 이메일이 바뀌면 메시지 버스로 **외부 시스템에 알린다**

**초기 구현**

```ts
class User {
  userId: number;
  email: string;
  type: 'Customer' | 'Employee';

  changeEmail(userId: number, newEmail: string) {
    const data = Database.getUserById(userId);         // 암시적 의존성
    this.userId = userId;
    this.email = data.email;
    this.type = data.type;

    if (this.email === newEmail) return;

    const companyData = Database.getCompany();          // 암시적 의존성
    const companyDomainName = companyData.domain;
    let numberOfEmployees = companyData.numberOfEmployees;

    const emailDomain = newEmail.split('@')[1];
    const isEmailCorporate = emailDomain === companyDomainName;
    const newType = isEmailCorporate ? 'Employee' : 'Customer';

    if (this.type !== newType) {
      const delta = newType === 'Employee' ? 1 : -1;
      numberOfEmployees += delta;
      Database.saveCompany(numberOfEmployees);
    }

    this.email = newEmail;
    this.type = newType;
    Database.saveUser(this);
    MessageBus.sendEmailChangedMessage(this.userId, newEmail);
  }
}
```

**명시적 의존성, 암시적 의존성**

| 구분 | 의미 | 예 |
| --- | --- | --- |
| 명시적 의존성 | 생성자나 메서드의 매개변수로 받는 의존성. 코드만 봐도 무엇에 의존하는지 보인다 | `constructor(db: Database)` |
| 암시적 의존성 | 코드 안에서 직접 가져다 쓰는 의존성. 시그니처에 드러나지 않는다 | `Database.getUserById()` 같은 정적 호출 |

위 `User`는 `Database`와 `MessageBus`를 **암시적으로** 쓴다. 테스트에서 이 둘을 바꿔 끼울 방법이 없어서, 실제 DB와 메시지 버스가 없으면 테스트할 수 없다.

**활성화 레코드 패턴**

도메인 클래스가 **스스로 DB에서 자신을 읽고 저장하는** 패턴이다. 위 `User`가 바로 이 구조다. 단순한 프로젝트에서는 편하지만, 비즈니스 로직과 DB 접근이 한 클래스에 섞여서 코드가 커질수록 지나치게 복잡한 코드가 된다.

### 1단계: 암시적 의존성을 명시적으로

`Database`와 `MessageBus`를 인터페이스로 만들고 생성자로 주입한다.

```ts
class User {
  constructor(private database: IDatabase, private messageBus: IMessageBus) {}

  changeEmail(userId: number, newEmail: string) {
    const data = this.database.getUserById(userId);
    // ... 이하 로직 동일
  }
}
```

테스트에서 목을 끼워 넣을 수는 있게 됐다. 하지만 **도메인 클래스가 여전히 외부 의존성을 갖고 있다.** 로직이 복잡하고 협력자도 많아서, 여전히 지나치게 복잡한 코드다. 테스트하려면 목을 많이 만들어야 하고 테스트도 쉽게 깨진다.

### 2단계: 애플리케이션 서비스 계층 도입

외부 의존성과의 통신을 `User`에서 빼서 **애플리케이션 서비스(컨트롤러)**로 옮긴다.

```ts
// 험블 컨트롤러: DB·메시지 버스와 연결만 한다
class UserController {
  private database = new Database();
  private messageBus = new MessageBus();

  changeEmail(userId: number, newEmail: string) {
    const data = this.database.getUserById(userId);
    const user = new User(data.userId, data.email, data.type); // 직접 재구성

    const companyData = this.database.getCompany();
    const newNumberOfEmployees = user.changeEmail(
      newEmail,
      companyData.domain,
      companyData.numberOfEmployees,
    );

    this.database.saveCompany(newNumberOfEmployees);
    this.database.saveUser(user);
    this.messageBus.sendEmailChangedMessage(userId, newEmail);
  }
}

// 도메인 클래스: 값만 받아 결정한다
class User {
  changeEmail(newEmail: string, companyDomainName: string, numberOfEmployees: number): number {
    if (this.email === newEmail) return numberOfEmployees;
    // ... 결정 로직
    return numberOfEmployees;
  }
}
```

**험블 컨트롤러**

`UserController`는 스스로 결정하지 않고 DB, 메시지 버스, `User` 사이를 연결만 한다. 협력자는 많지만 로직이 단순한 험블 객체다.

이제 `User`는 협력자 없이 값만 받아서 단위 테스트하기 쉬워졌다. 하지만 아직 문제가 남아 있다.

- 컨트롤러가 DB의 원시 데이터로 `User`를 **직접 재구성**한다. 이 부분에 로직이 섞여 있다
- `User`가 바뀐 직원 수를 반환한다. 직원 수는 사용자가 아니라 회사의 정보라서 책임이 어색하다
- 이메일이 바뀌지 않아도 메시지를 보낸다

### 3단계: 애플리케이션 서비스 복잡도 낮추기

DB의 원시 데이터를 도메인 객체로 바꾸는 재구성 로직을 컨트롤러에서 뺀다.

- **ORM 라이브러리를 쓸 수 있으면** ORM이 DB 데이터를 도메인 객체로 자동으로 바꿔 준다
- **ORM을 쓸 수 없으면** 재구성 로직을 담당하는 **팩토리 클래스**를 따로 만든다

```ts
class UserFactory {
  static create(data: UserRow): User {
    if (data.type !== 'Customer' && data.type !== 'Employee') {
      throw new Error('잘못된 사용자 유형');
    }
    return new User(data.userId, data.email, data.type);
  }
}

// 컨트롤러
const user = UserFactory.create(this.database.getUserById(userId));
```

> 팩토리는 협력자 없이 값만 받아 객체를 만드는 깊고 좁은 코드라서 단위 테스트하기 쉽다.
> **ORM(Object-Relational Mapping)**: DB 테이블의 행과 코드의 객체를 서로 자동으로 바꿔 주는 도구. 예: TypeORM, Prisma

### 4단계: 새 Company 클래스 소개

직원 수와 회사 도메인은 회사의 정보다. 이를 **`Company` 클래스**로 옮긴다.

```ts
class Company {
  constructor(public domainName: string, public numberOfEmployees: number) {}

  changeNumberOfEmployees(delta: number) {
    if (this.numberOfEmployees + delta < 0) throw new Error('직원 수는 음수일 수 없다');
    this.numberOfEmployees += delta;
  }

  isEmailCorporate(email: string): boolean {
    return email.split('@')[1] === this.domainName;
  }
}

class User {
  changeEmail(newEmail: string, company: Company) {
    if (this.email === newEmail) return;

    const newType = company.isEmailCorporate(newEmail) ? 'Employee' : 'Customer';
    if (this.type !== newType) {
      const delta = newType === 'Employee' ? 1 : -1;
      company.changeNumberOfEmployees(delta);
    }

    this.email = newEmail;
    this.type = newType;
  }
}

// 컨트롤러
const user = UserFactory.create(this.database.getUserById(userId));
const company = CompanyFactory.create(this.database.getCompany());

user.changeEmail(newEmail, company);

this.database.saveCompany(company);
this.database.saveUser(user);
this.messageBus.sendEmailChangedMessage(userId, newEmail);
```

**`ChangeNumberOfEmployees`, `IsEmailCorporate` 두 메서드는 "묻지 말고 말하라" 원칙을 지키는 데 도움이 된다.**

> **묻지 말고 말하라(Tell, Don't Ask)**: 객체에서 데이터를 꺼내(묻기) 바깥에서 판단하지 말고, 객체에게 일을 시키라(말하기)는 원칙이다.
> - ✕ 묻기: `company.domainName`을 꺼내서 `User`가 직접 비교하고, `company.numberOfEmployees`를 꺼내서 직접 더한다
> - ○ 말하기: `company.isEmailCorporate(email)`, `company.changeNumberOfEmployees(delta)`로 회사에게 맡긴다
> 데이터와 그 데이터를 다루는 로직이 같은 클래스에 모여서 응집도가 높아진다.

**함수형 아키텍처와 비슷하다.**

도메인 클래스(`User`, `Company`)는 협력자 없이 값만 받아 결정하고, 컨트롤러가 외부 의존성과 통신을 맡는다. 함수형 코어와 가변 셸로 나뉜 구조와 같다.

**차이는 부작용 처리다.**

| | 함수형 아키텍처 | 이 리팩터링 결과 |
| --- | --- | --- |
| 도메인의 결과 | 결정 내용을 **값으로 반환**한다. 스스로 상태를 바꾸지 않는다 | 도메인 객체가 **자기 상태를 직접 바꾼다** (`user.email`, `company.numberOfEmployees` 변경) |
| 부작용 | 도메인에 없다 | 도메인 객체의 **메모리 안에서만** 일어난다. DB에 반영하는 건 컨트롤러의 몫이다 |

도메인 객체의 상태 변경은 메모리 안에서만 일어나는 부작용이라 테스트에 문제가 없다. 테스트에서는 `changeEmail()`을 호출한 뒤 `user.type`, `company.numberOfEmployees`가 기대대로 바뀌었는지만 확인하면 된다.

```ts
test('회사 도메인 이메일로 바꾸면 직원이 되고 직원 수가 늘어난다', () => {
  const company = new Company('mycorp.com', 1);
  const user = new User(1, 'user@gmail.com', 'Customer');

  user.changeEmail('new@mycorp.com', company);

  expect(user.type).toBe('Employee');
  expect(company.numberOfEmployees).toBe(2);
});
```
