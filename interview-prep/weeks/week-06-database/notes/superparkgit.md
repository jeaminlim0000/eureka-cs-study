# 면접 06회차 · 서희 (@superparkgit)

- 정리일·스터디일: 2026.12.15
- 회차 이슈: [면접 06회차 · 데이터베이스 #69](https://github.com/jeaminlim0000/eureka-cs-study/issues/69)
- 공통 주제: 조인과 제약 조건 / 인덱스와 실행 계획 / 트랜잭션·격리 수준·락
- 면접 질문: [조인과 제약 조건 #70](https://github.com/jeaminlim0000/eureka-cs-study/discussions/70) · [인덱스와 실행 계획 #71](https://github.com/jeaminlim0000/eureka-cs-study/discussions/71) · [트랜잭션·격리 수준·락 #72](https://github.com/jeaminlim0000/eureka-cs-study/discussions/72)

SQL과 구현별 설명은 PostgreSQL 16을 기준으로 한 학습용 예시입니다. 실제 프로젝트의 DBMS·버전·설정·데이터 분포에 따라 확인이 필요합니다.

## 1. 조인과 제약 조건

### 핵심 개념

테이블은 행과 열로 데이터를 저장하는 구조입니다. 회원 테이블과 주문 테이블을 따로 두고, 주문에 회원 번호를 저장하면 두 데이터를 연결할 수 있습니다.

| 개념 | 역할 |
| --- | --- |
| PK | 행을 식별하며 중복과 NULL을 허용하지 않는 키 |
| FK | 참조하는 값이 상대 테이블의 참조 대상에 존재하도록 관계를 제한 |
| UNIQUE | 지정한 컬럼 또는 컬럼 조합의 중복을 제한 |
| NOT NULL | 값이 비어 있는 NULL 상태를 제한 |
| JOIN | 조건에 따라 여러 테이블의 행을 연결해 조회 |

JOIN은 조회 연산이고 제약 조건은 저장되는 데이터의 규칙입니다. FK가 있어야만 JOIN할 수 있는 것은 아닙니다. PostgreSQL의 일반 UNIQUE는 기본적으로 NULL들을 서로 다른 것으로 취급하므로, 필수 값이면 NOT NULL도 함께 검토합니다. NULL은 숫자 0이나 빈 문자열과 다릅니다.

### 코드 예시

```sql
CREATE TABLE members (
    member_id BIGINT PRIMARY KEY,
    email TEXT NOT NULL UNIQUE
);

CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    member_id BIGINT NOT NULL REFERENCES members(member_id),
    status TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL
);
```

FK는 존재하지 않는 회원을 참조하는 주문을 제한하지만, 회원 한 명이 여러 주문을 갖는 것까지 막지는 않습니다. 참조 컬럼을 NOT NULL로 정한 이유는 이 예시에서 회원 없는 주문을 허용하지 않기 때문입니다.

### INNER JOIN과 LEFT JOIN

INNER JOIN은 연결 조건에 맞는 행을 반환합니다. LEFT JOIN은 왼쪽 행을 남기며 오른쪽에 맞는 행이 없으면 오른쪽 컬럼을 NULL로 채웁니다.

```sql
SELECT m.member_id, COUNT(o.order_id) AS paid_order_count
FROM members m
LEFT JOIN orders o
    ON o.member_id = m.member_id AND o.status = 'PAID'
GROUP BY m.member_id;
```

위 쿼리는 결제 완료 주문만 연결하고 회원별 건수를 집계하는 예시입니다. 오른쪽 조건을 WHERE에 두면 연결되지 않은 행의 NULL도 그 조건을 통과하지 못해 일부 회원이 빠질 수 있습니다.

`COUNT(*)`는 결과 행 수를, `COUNT(o.order_id)`는 해당 값이 NULL이 아닌 행 수를 셉니다. 일대다 조인에서는 회원 행이 주문 수만큼 늘어날 수 있으므로 무엇을 집계하는지 먼저 정합니다. WHERE는 그룹화 전 행을, HAVING은 그룹화한 결과를 제한하는 데 사용합니다.

### 참고 자료

- [PostgreSQL 16 · 테이블 표현식과 조인](https://www.postgresql.org/docs/16/queries-table-expressions.html)
- [PostgreSQL 16 · 제약 조건](https://www.postgresql.org/docs/16/ddl-constraints.html)
- [PostgreSQL 16 · COUNT 등 집계 함수](https://www.postgresql.org/docs/16/functions-aggregate.html)

## 2. 인덱스와 실행 계획

### 핵심 개념과 동작 원리

인덱스는 조건에 맞는 데이터를 찾는 데 사용하는 추가 자료구조입니다. 책의 찾아보기처럼 확인할 범위를 줄일 수 있지만, 공간을 쓰고 데이터 변경 시 인덱스도 관리해야 합니다.

인덱스가 있다는 사실과 실제 실행에 사용된다는 사실은 다릅니다. DB는 통계와 예상 비용 등을 바탕으로 실행 계획을 선택합니다. 작은 테이블이나 조건에 맞는 행이 많은 경우에는 전체 조회가 유리할 수도 있습니다.

### 쿼리와 인덱스를 함께 보기

회원 101의 결제 완료 주문을 최신순으로 20개 조회하는 예시입니다. 실제 서비스에서는 입력값을 바인딩합니다.

```sql
SELECT order_id, created_at
FROM orders
WHERE member_id = 101 AND status = 'PAID'
ORDER BY created_at DESC, order_id DESC
LIMIT 20;
```

검토할 수 있는 복합 B-tree 인덱스 후보는 다음과 같습니다.

```sql
CREATE INDEX orders_member_status_recent_idx
ON orders (member_id, status, created_at DESC, order_id DESC);
```

회원과 상태로 범위를 좁힌 뒤 정렬 순서대로 읽는 방식을 검토한 후보입니다. PostgreSQL 16의 복합 B-tree는 선두 컬럼의 동등 조건 등이 탐색 범위를 줄이는 데 중요합니다. 모든 쿼리에 같은 컬럼 순서가 최적이라고 단정하지 않습니다.

created_at이 같은 주문도 순서를 정할 수 있도록 order_id를 함께 정렬합니다. 깊은 OFFSET 페이지는 건너뛸 행의 처리 비용도 고려하며, 커서 페이지네이션을 쓴다면 같은 정렬값을 가진 행까지 구분할 기준이 필요합니다.

### 실행 계획에서 확인할 내용

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT order_id, created_at
FROM orders
WHERE member_id = 101 AND status = 'PAID'
ORDER BY created_at DESC, order_id DESC
LIMIT 20;
```

- 어떤 스캔·조인·정렬 방식을 선택했는지 확인합니다.
- 예상 행 수와 실제 행 수, 반복 횟수, 필터로 버린 행과 읽은 버퍼를 비교합니다.
- 상위 노드와 하위 노드의 시간이 포함 관계일 수 있으므로 표시 시간을 단순히 모두 합하지 않습니다.
- 같은 조건에서 데이터 분포·통계·캐시 영향을 고려해 전후 처리 시간과 읽은 양을 비교합니다.
- 조회 개선과 함께 INSERT·UPDATE 비용, 인덱스 용량과 다른 쿼리의 영향을 확인합니다.

EXPLAIN은 예상 계획을 보여주고, ANALYZE 옵션을 붙이면 실제로 쿼리를 실행해 측정합니다. 변경 쿼리에 적용할 때는 실제 변경 효과까지 고려해야 합니다. 위 SQL은 실행하지 않았으므로 실행 계획이나 개선 수치를 제시하지 않습니다.

### 참고 자료

- [PostgreSQL 16 · 복합 인덱스](https://www.postgresql.org/docs/16/indexes-multicolumn.html)
- [PostgreSQL 16 · EXPLAIN 읽기](https://www.postgresql.org/docs/16/using-explain.html)

## 3. 트랜잭션·격리 수준·락

### 핵심 개념

트랜잭션은 여러 DB 작업을 하나의 성공·실패 단위로 다룹니다. 주문 저장과 주문 항목 저장을 함께 확정하거나 취소하는 것이 예입니다.

| ACID | 의미 |
| --- | --- |
| 원자성 | 하나의 트랜잭션으로 묶인 작업을 전부 반영하거나 취소 |
| 일관성 | 제약 조건과 올바르게 작성한 로직에 따라 데이터 규칙 유지 |
| 격리성 | 동시에 실행하는 트랜잭션이 서로 관찰·간섭하는 방식 제어 |
| 지속성 | 커밋한 변경을 장애 후에도 유지하도록 보장하는 성질 |

DB가 모든 업무 규칙을 자동으로 알아서 지켜 주지는 않습니다. 또한 DB 트랜잭션이 외부 결제 API의 효과까지 함께 롤백해 주지는 않습니다.

### 격리 수준과 읽기 현상

- Dirty Read: 다른 트랜잭션의 미커밋 변경을 읽는 현상입니다.
- Non-repeatable Read: 같은 행을 다시 읽었을 때 다른 트랜잭션의 커밋으로 값이 달라지는 현상입니다.
- Phantom Read: 같은 조건을 다시 조회했을 때 다른 트랜잭션의 커밋으로 결과 행 집합이 달라지는 현상입니다.

| PostgreSQL 16 기준 | 확인할 특징 |
| --- | --- |
| READ UNCOMMITTED | 실제로 READ COMMITTED처럼 동작 |
| READ COMMITTED | 각 명령의 스냅샷을 사용하며 같은 트랜잭션의 후속 조회가 새 커밋을 볼 수 있음 |
| REPEATABLE READ | 트랜잭션 스냅샷을 사용하며 팬텀도 방지하지만 모든 직렬화 이상을 막지는 않음 |
| SERIALIZABLE | 성공한 실행이 직렬 실행과 같은 효과를 갖도록 제어하며 직렬화 실패 시 재시도 필요 |

격리 수준의 이름만으로 모든 DBMS의 세부 동작을 같다고 설명하지 않습니다. 트랜잭션으로 묶었다고 모든 동시성 충돌이 사라지는 것도 아닙니다.

### 중복 쿠폰을 막는 데이터 규칙

```sql
CREATE TABLE event_coupons (
    coupon_id BIGINT PRIMARY KEY,
    member_id BIGINT NOT NULL REFERENCES members(member_id),
    event_id BIGINT NOT NULL,
    UNIQUE (member_id, event_id)
);
```

회원별·이벤트별 한 장이라는 규칙을 DB의 복합 UNIQUE로 표현한 학습용 스키마입니다. coupon_id만 PK라면 서로 다른 번호의 쿠폰 두 장이 같은 회원·이벤트로 저장될 수 있습니다.

READ COMMITTED에서 두 요청이 각각 발급 내역이 없다고 읽은 뒤 저장하면 조회 결과만으로 중복을 막을 수 없습니다. 위 제약을 두면 동일 조합의 두 INSERT가 모두 커밋되는 것을 제한합니다. 충돌 시 기존 발급 결과를 돌려줄지 중복 오류로 응답할지는 업무 계약으로 정합니다.

PostgreSQL에서 제약 위반 오류가 난 트랜잭션은 적절한 롤백 처리가 필요합니다. 오류를 잡고 같은 실패 상태의 트랜잭션에서 바로 조회를 계속할 수 있다고 가정하지 않습니다.

### 낙관적 제어·비관적 락과 대기

| 방식 | 동작 관점 | 함께 고려할 내용 |
| --- | --- | --- |
| 낙관적 동시성 제어 | 저장 시 버전 등의 조건으로 중간 변경 확인 | 충돌 감지 후 실패·재시도 처리 |
| 비관적 락 | 변경에 필요한 행 등을 잠그고 경쟁 접근 제어 | 대기 시간, 잠금 범위, 데드락 |

낙관적 방식은 버전 조건을 포함한 UPDATE의 반영 행 수 등을 확인합니다. 비관적 방식의 SELECT FOR UPDATE는 조회한 행을 잠그지만, PostgreSQL에서 조회되지 않은 쿠폰 행 자체를 잠가 이후 INSERT를 모두 차단하는 해법으로 가정하면 안 됩니다.

락 대기는 다른 작업이 끝나면 진행할 수 있지만, 데드락은 락을 서로 기다리는 순환 관계입니다. PostgreSQL은 데드락을 감지하면 한 트랜잭션을 중단할 수 있습니다. 재시도 가능한 오류인지 구분하고 필요하다면 트랜잭션 전체를 제한적으로 재시도합니다.

서버 두 대는 JVM 메모리와 synchronized 락을 공유하지 않습니다. 4회차의 JVM 내부 동시성 제어와 6회차의 DB 제약·트랜잭션은 보호하는 범위가 다릅니다. 5회차의 요청 재시도에서도 DB 중복 방지와 처리 결과 확인을 함께 연결해 생각할 수 있습니다.

### 참고 자료

- [PostgreSQL 16 · 트랜잭션](https://www.postgresql.org/docs/16/tutorial-transactions.html)
- [PostgreSQL 16 · 격리 수준](https://www.postgresql.org/docs/16/transaction-iso.html)
- [PostgreSQL 16 · 락과 데드락](https://www.postgresql.org/docs/16/explicit-locking.html)
- [PostgreSQL 16 · UNIQUE 등 제약 조건](https://www.postgresql.org/docs/16/ddl-constraints.html)

## 확인 범위

공식 PostgreSQL 문서를 참고한 학습 자료입니다. SQL과 상황은 개념 설명용 예시이며 실제 프로젝트의 구현·장애 해결 경험을 나타내지 않습니다. DB 생성·SQL 실행·실행 계획 측정·동시성 테스트는 수행하지 않았습니다. 개인 답변·꼬리 질문·AI 참고 답변과 복습 기록은 주제별 Discussion에 남깁니다.
