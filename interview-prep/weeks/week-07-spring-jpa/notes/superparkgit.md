# 면접 07회차 · 서희 (@superparkgit)

- 정리일·스터디일: 2026.12.22
- 회차 이슈: [면접 07회차 · Spring과 JPA #74](https://github.com/jeaminlim0000/eureka-cs-study/issues/74)
- 공통 주제: Spring MVC 요청 흐름과 예외 처리 / `@Transactional`과 롤백 / 영속성 컨텍스트와 N+1
- 면접 질문: [MVC 요청 흐름과 예외 처리 #75](https://github.com/jeaminlim0000/eureka-cs-study/discussions/75) · [트랜잭션과 롤백 #76](https://github.com/jeaminlim0000/eureka-cs-study/discussions/76) · [영속성 컨텍스트와 N+1 #77](https://github.com/jeaminlim0000/eureka-cs-study/discussions/77)

Spring MVC와 Spring의 기본 프록시 기반 트랜잭션, Jakarta Persistence 3.1·Hibernate ORM 6.6을 참고한 학습용 정리입니다. 실제 프로젝트의 버전·설정·DB에 따라 확인해야 하며, 아래 코드는 별도 타입과 설정을 생략한 설명용 조각입니다.

## 1. Spring MVC 요청 흐름과 예외 처리

### 핵심 개념

브라우저의 요청이 바로 서비스 메서드로 들어오는 것은 아닙니다. 웹 요청을 Java 메서드 호출로 바꾸고, 반환값을 HTTP 응답으로 바꾸는 과정이 있습니다.

| 구성 요소 | 하는 일 |
| --- | --- |
| Servlet Filter | Servlet 앞뒤에서 요청·응답을 다룸. 보안 필터 등이 위치 |
| DispatcherServlet | Spring MVC 요청 처리를 조정하는 중앙 진입점 |
| HandlerMapping | URL·HTTP 메서드 등의 조건에 맞는 핸들러를 찾음 |
| HandlerAdapter | 찾은 핸들러를 실제로 호출하는 방법을 제공 |
| ArgumentResolver·메시지 변환기 | 매개변수를 준비하고 JSON 등의 본문을 Java 값으로 변환 |
| HandlerInterceptor | MVC 핸들러 실행 전후에 개입 |
| HandlerExceptionResolver | MVC 처리 중 예외를 응답 등으로 해결 |

일반적인 동기 요청은 필터 → DispatcherServlet → 핸들러 탐색·호출 → 컨트롤러 → 서비스 → 저장소 → 반환값 처리 순서로 볼 수 있습니다. `@RestController`의 응답 객체는 메시지 변환기를 통해 JSON 등으로 직렬화됩니다. 모든 요청에 서비스·저장소 호출이 필요한 것은 아닙니다.

### 입력 검증과 예외 응답

`@RequestBody`는 본문을 객체로 읽고, `@Valid`는 선언한 검증 제약을 확인하도록 연결합니다. 잘못된 JSON이나 입력 검증 실패는 컨트롤러 메서드 본문에 들어가기 전에 발생할 수 있습니다. 서비스의 업무 규칙 위반과 입력 형식 오류를 구분해 응답 계약을 정합니다.

```java
record OrderCreateRequest(@jakarta.validation.constraints.Positive long quantity) {
}

record ErrorResponse(String code, String message) {
}

@RestControllerAdvice
class ApiExceptionHandler {
    @ExceptionHandler(OrderNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    ErrorResponse handleOrderNotFound(OrderNotFoundException exception) {
        return new ErrorResponse("ORDER_NOT_FOUND", "주문을 찾을 수 없습니다.");
    }
}
```

`OrderNotFoundException`은 학습용 도메인 예외 이름입니다. 상세 예외나 내부 스택을 응답에 그대로 노출하지 않습니다. 모든 예외를 200으로 바꾸면 HTTP 실패 의미가 사라집니다.

MVC의 `@ExceptionHandler`는 DispatcherServlet의 예외 해결 흐름에 속합니다. 필터에서 요청을 넘기기 전에 발생한 예외가 자동으로 같은 Advice에서 처리된다고 가정하면 안 됩니다. Spring Security의 인증·인가 실패는 해당 보안 처리 지점도 확인합니다. 응답이 이미 전송됐는지도 중요합니다.

### 참고 자료

- [Spring · DispatcherServlet](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html)
- [Spring · MVC 예외 해결](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/exceptionhandlers.html)
- [Spring · @ExceptionHandler](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-exceptionhandler.html)
- [Spring · 입력 검증](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-validation.html)

## 2. @Transactional과 롤백

### 핵심 개념과 동작 원리

트랜잭션은 주문과 주문 항목 저장처럼 함께 성공·실패해야 하는 DB 작업의 범위를 정합니다. `@Transactional`은 Spring이 그 경계를 적용하도록 하는 메타데이터입니다.

기본 프록시 방식에서는 호출자 → Spring 프록시 → 대상 메서드 순서로 진입합니다. 트랜잭션 인터셉터는 설정에 따라 시작하거나 기존 트랜잭션에 참여하고, 반환·예외와 롤백 규칙을 확인해 종료를 처리합니다. 애너테이션만 붙이고 프록시를 거치지 않으면 새 경계가 적용되지 않습니다.

```java
@Service
class OrderService {
    private final OrderRepository orders;
    private final OrderLineRepository lines;

    OrderService(OrderRepository orders, OrderLineRepository lines) {
        this.orders = orders;
        this.lines = lines;
    }

    @Transactional
    public void place(Order order, OrderLine line) {
        orders.save(order);
        lines.save(line);
    }
}
```

외부 빈에서 위 서비스의 프록시를 호출하고 두 저장소가 같은 트랜잭션 자원을 사용한다는 전제의 예시입니다. 같은 객체의 다른 메서드에서 `this.place(...)`를 호출하면 이 애너테이션의 프록시 처리를 새로 거치지 않습니다. 이미 외부 트랜잭션이 있다면 그 트랜잭션은 있을 수 있으므로, 내부 호출은 언제나 무트랜잭션이라고 단정하지 않습니다.

### 예외와 전파를 함께 보기

- 기본 규칙에서는 `RuntimeException`과 `Error`가 롤백 대상이며 checked exception은 기본적으로 그렇지 않습니다. `rollbackFor`와 전역 롤백 정책 등 실제 설정을 함께 봅니다.
- 메서드 안에서 예외를 잡아 정상 반환하면 프록시가 그 예외를 관찰하지 못합니다. 다만 하위 참여 트랜잭션이나 DB 오류로 이미 rollback-only가 됐다면 정상 반환해도 커밋되지 않을 수 있습니다.
- `REQUIRED`는 기존 트랜잭션에 참여하고 없으면 시작합니다. `REQUIRES_NEW`는 별도 물리 트랜잭션을 사용하므로 바깥 롤백이 안쪽 커밋을 취소하지 않습니다. 추가 연결 사용과 풀 부족도 고려합니다.
- `readOnly = true`를 모든 DB에서 쓰기를 차단하는 강제 보안 장치로 이해하지 않습니다.
- DB 트랜잭션이 외부 결제·메일 발송까지 되돌리지는 않습니다.

### 확인 방법

호출 경로·프록시·실제 트랜잭션 시작과 종료 로그를 확인합니다. 통합 테스트에서는 Spring에서 받은 서비스 빈을 호출하고, 두 번째 작업의 실패를 유발한 뒤 **별도 조회 경계에서 DB에 남은 행**을 확인합니다. 테스트 메서드 자체의 트랜잭션이 실제 경계 문제를 가리지 않도록 구성합니다. 예외가 발생했다는 사실이나 INSERT 로그만으로 최종 롤백 여부를 판단하지 않습니다.

### 참고 자료

- [Spring · @Transactional과 프록시](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
- [Spring · 롤백 규칙](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html)
- [Spring · 트랜잭션 전파](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)

## 3. 영속성 컨텍스트와 N+1

### 핵심 개념

JPA는 Java 객체와 관계형 데이터를 연결하는 표준 API이고 Hibernate는 그 구현체 중 하나입니다. 영속성 컨텍스트는 엔티티의 식별성과 변경을 관리하는 작업 공간입니다. DB 자체나 서버 전체 공용 캐시와는 구분합니다.

같은 컨텍스트에서 이미 관리 중인 엔티티를 ID로 `find`하면 그 인스턴스를 사용할 수 있습니다. 이를 1차 캐시라고 설명하지만, 임의의 JPQL 조회까지 모두 SQL 없이 처리한다는 뜻은 아닙니다. 관리 상태의 객체 변경은 flush 시 DB 변경으로 반영될 수 있습니다. 분리된 객체의 필드만 바꾼다고 자동 저장되는 것은 아닙니다.

```java
@Transactional
public void changeName(long memberId, String newName) {
    Member member = entityManager.find(Member.class, memberId);
    if (member == null) {
        throw new IllegalArgumentException("회원을 찾을 수 없습니다.");
    }
    member.changeName(newName);
}
```

일반적인 쓰기 트랜잭션과 관리 상태를 전제한 변경 감지 예시입니다. 엔티티·EntityManager 주입 등은 생략했습니다. `flush()`는 변경을 DB에 동기화하는 것이고 `commit`은 트랜잭션을 확정하는 것입니다. SQL이 먼저 실행돼도 이후 롤백될 수 있습니다. SQL 시점은 flush 모드·쿼리·식별자 전략에 따라 달라집니다.

### N+1과 조회 설계

목록을 가져오는 조회 뒤에 각 항목의 연관 데이터를 가져오는 조회가 반복되는 형태를 N+1 문제라고 부릅니다. `LAZY`는 필요 시 로딩하는 전략이고, `EAGER`는 즉시 로딩 요구이므로 둘 중 하나로 바꾼다고 SQL JOIN 한 번이 보장되지는 않습니다.

```java
List<Order> orders = orderRepository.findRecent();
for (Order order : orders) {
    String memberName = order.getMember().getName();
}
```

이 예시는 초기화되지 않은 연관 회원에 접근하며 추가 조회가 발생할 수 있습니다. 같은 회원을 공유하거나 캐시·배치 설정이 있으면 추가 횟수는 달라집니다. SQL 수뿐 아니라 읽은 행 수·조회 시간·응답에 필요한 필드를 함께 봅니다.

| 후보 | 검토할 내용 |
| --- | --- |
| Fetch join | 필요한 연관 데이터를 조회 시 함께 가져옴. 일반 join과 목적이 다름 |
| EntityGraph | 조회별로 필요한 연관 로딩 계획을 지정. 실제 SQL은 확인 필요 |
| 배치 로딩 | 여러 연관 대상을 묶어서 조회해 왕복 감소 |
| DTO projection | 응답에 필요한 필드를 직접 조회 |

주문 목록과 회원 이름만 필요하면 to-one fetch join이나 DTO 조회를 검토할 수 있습니다. 컬렉션 fetch join에 페이지 제한을 함께 걸면 행 증폭과 메모리 페이지 처리 등의 문제가 생길 수 있어, 주문 ID를 먼저 페이징하고 필요한 데이터를 추가 조회하는 방법도 비교합니다. 일괄 조회한 결과의 정렬도 다시 맞춰야 합니다.

### 확인 방법과 앞 회차 연결

새 영속성 컨텍스트와 대표 데이터로 시작해 최초 조회와 DTO 변환을 포함한 SQL을 확인합니다. 데이터 수 증가에 따른 쿼리 수, 페이지 내용·순서·총건수, 지연과 읽은 양을 비교합니다. 바깥에서 엔티티를 직렬화하며 지연 로딩이 추가 발생하는지도 봅니다.

1회차의 DI는 서비스·저장소를 연결하고, 이번 회차는 그 호출에 프록시·트랜잭션과 영속성 관리가 어떻게 붙는지 다룹니다. 5회차 HTTP 요청은 MVC를 통해 들어오며, 6회차 JOIN·인덱스·트랜잭션 지식은 JPA가 만든 실제 SQL과 최종 DB 결과를 판단하는 근거가 됩니다.

### 참고 자료

- [Jakarta Persistence · EntityManager](https://jakarta.ee/specifications/persistence/3.1/apidocs/jakarta.persistence/jakarta/persistence/EntityManager.html)
- [Hibernate ORM 6.6 · 영속성·flush·fetching](https://docs.hibernate.org/orm/6.6/userguide/html_single/)
- [Spring Data JPA · 조회 메서드와 EntityGraph](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)

## 확인 범위

공식 문서에 근거한 개념 노트 초안입니다. 코드 컴파일·Spring 실행·실제 DB의 커밋/롤백 테스트·SQL 수 측정·성능 비교는 수행하지 않았습니다. 자동 검사로 문서 형식과 링크 표기·공백을 확인하며, 면접 답변과 피드백은 주제별 Discussion에 기록합니다. 개인의 실제 구현·장애 해결 경험으로 사용하지 않습니다.
