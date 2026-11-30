# 면접 04회차 · 서희 (@superparkgit)

- 정리일: 2026.11.30
- 스터디일: 2026.12.01
- 회차 이슈: [면접 04회차 · 동시성 #55](https://github.com/jeaminlim0000/eureka-cs-study/issues/55)
- 공통 주제: 경쟁 상태·원자성·가시성 / 락과 데드락 / 스레드 풀과 대기열
- 면접 질문: [경쟁 상태 #56](https://github.com/jeaminlim0000/eureka-cs-study/discussions/56) · [락과 데드락 #57](https://github.com/jeaminlim0000/eureka-cs-study/discussions/57) · [스레드 풀 #58](https://github.com/jeaminlim0000/eureka-cs-study/discussions/58)

## 1. 경쟁 상태·원자성·가시성

### 핵심 개념

스레드는 프로그램 안에서 일을 실행하는 흐름입니다. 여러 요청이 같은 객체를 사용하면 객체의 필드를 함께 읽거나 바꿀 수 있습니다. 이때 실행 순서에 따라 결과가 달라지는 경쟁 상태가 생길 수 있습니다.

| 개념 | 이해할 내용 | 예시 |
| --- | --- | --- |
| 원자성 | 다른 작업이 중간 상태에 끼어들지 못하도록 하나의 연산으로 다루는 성질 | 카운터를 1 증가시키는 작업 |
| 가시성 | 한 스레드의 변경을 다른 스레드가 올바르게 관찰할 수 있는지에 관한 성질 | 종료 플래그를 바꾼 뒤 작업 스레드가 그 값을 읽는 상황 |
| 경쟁 상태 | 여러 작업의 실행 순서에 따라 결과가 달라지는 상황 | 두 요청이 같은 수량을 읽고 각각 변경하는 상황 |

### count++를 나누어 보기

`count++`는 개념적으로 기존 값을 읽고, 1을 더하고, 결과를 쓰는 작업입니다. 처음 값이 0일 때 다음 순서가 가능합니다.

| 순서 | 스레드 A | 스레드 B |
| --- | --- | --- |
| 1 | 0을 읽음 | |
| 2 | | 0을 읽음 |
| 3 | 1을 저장 | |
| 4 | | 1을 저장 |

두 번 증가시켰지만 마지막 값은 1입니다. 필드를 `volatile`로 선언해도 이 읽기·계산·쓰기 전체가 원자적으로 묶이지는 않습니다.

`volatile` 쓰기와 이후 같은 변수의 읽기 사이에는 Java 메모리 모델이 정한 가시성·순서 보장이 있습니다. 이를 다른 스레드의 CPU 캐시를 매 순간 즉시 갱신한다는 뜻으로 설명하지 않습니다.

### 코드 예시

하나의 정수 카운터를 원자적으로 증가시키는 학습용 코드입니다.

```java
import java.util.concurrent.atomic.AtomicInteger;

class RequestCounter {
    private final AtomicInteger count = new AtomicInteger();

    int increment() {
        return count.incrementAndGet();
    }

    int getCount() {
        return count.get();
    }
}
```

`incrementAndGet()`은 증가 연산을 원자적으로 수행합니다. 하지만 `get()`으로 한도를 확인한 다음 별도로 증가시키면 두 호출 전체가 원자적인 것은 아닙니다. 여러 필드의 조건 확인과 변경을 함께 보호해야 한다면 같은 락으로 전체 구간을 보호하는 등의 설계를 검토합니다.

### 서비스 코드에 연결하기

- 요청마다 다른 사용자 ID나 금액은 공유 서비스 필드에 저장하지 않고 매개변수와 지역 변수로 전달하는 방법을 검토합니다.
- 지역 변수의 참조가 가리키는 객체는 공유될 수 있으므로 실제 객체의 공유 경로까지 확인합니다.
- `final`은 필드 참조의 재할당을 제한합니다. 그 객체의 내부 상태 변경까지 막지는 않습니다.
- JVM 안의 락이나 카운터는 별도 서버의 메모리와 공유되지 않습니다. 여러 서버가 같은 DB 수량을 바꾼다면 DB의 조건부 갱신·락·트랜잭션 등으로 전체 변경을 제어할 방법을 검토합니다.

### 참고 자료

- [Java 언어 명세 · 스레드와 메모리 모델](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html)
- [Java AtomicInteger](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html)

## 2. 락과 데드락

### 핵심 개념과 동작 원리

락은 여러 스레드가 동시에 수행하면 안 되는 구간에 진입하는 순서를 제어하는 도구입니다. 같은 공유 상태에 접근하는 코드들이 같은 락과 규칙을 사용해야 보호가 됩니다.

`synchronized`는 지정한 객체의 모니터 락을 사용하고 블록을 벗어날 때 락을 해제합니다. 인스턴스의 `synchronized` 메서드는 해당 인스턴스의 락을 사용하므로 서로 다른 인스턴스끼리 자동으로 배제되지는 않습니다.

`ReentrantLock`은 명시적으로 획득·해제하며, 시간 제한을 둔 획득 시도나 인터럽트 가능한 대기 등의 기능을 제공합니다. 락을 획득했다면 예외가 발생해도 해제하도록 `finally`를 사용합니다.

### 코드 예시

같은 객체의 잔액을 변경하거나 읽을 때 같은 락을 사용하는 학습용 코드입니다. 실제 결제·계좌의 DB 트랜잭션을 구현한 코드는 아닙니다.

```java
import java.util.concurrent.locks.ReentrantLock;

class Balance {
    private final ReentrantLock lock = new ReentrantLock();
    private long amount;

    void add(long delta) {
        lock.lock();
        try {
            amount += delta;
        } finally {
            lock.unlock();
        }
    }

    long getAmount() {
        lock.lock();
        try {
            return amount;
        } finally {
            lock.unlock();
        }
    }
}
```

### 데드락이 생기는 순서

1. 스레드 A가 계좌 락을 잡습니다.
2. 스레드 B가 거래 기록 락을 잡습니다.
3. A는 B가 가진 거래 기록 락을 기다립니다.
4. B는 A가 가진 계좌 락을 기다립니다.

두 스레드는 자기 락을 놓지 않은 채 상대 락을 기다려 진행하지 못합니다. 여러 락을 함께 써야 한다면 모든 경로에서 획득 순서를 통일하거나, 보호 범위를 검토해 하나의 락으로 관리할 수 있습니다.

시간 제한을 둔 `tryLock()`을 사용하더라도 획득 실패 시 이미 잡은 락의 해제와 작업 취소·재시도 방식을 설계해야 합니다. 스레드를 늘리거나 무작정 재시도하는 것만으로 문제를 해결하지 않습니다.

### 서버가 멈춘 것처럼 보일 때

- 스레드 덤프에서 어떤 락을 보유하고 무엇을 기다리는지 확인합니다. 시점을 달리한 덤프에서 진행 여부도 비교합니다.
- 락 대기와 DB·외부 API 응답 대기를 구분합니다. CPU 사용량이 낮다는 이유만으로 정상이라고 판단하지 않습니다.
- 락을 가진 채 느린 외부 호출을 수행하면 대기 시간이 늘 수 있으므로 보호할 상태와 작업 범위를 검토합니다.

### 참고 자료

- [Java 언어 명세 · synchronized와 모니터](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html#jls-17.1)
- [Java ReentrantLock](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html)
- [Java ThreadMXBean · 데드락 탐지](https://docs.oracle.com/en/java/javase/21/docs/api/java.management/java/lang/management/ThreadMXBean.html)

## 3. 스레드 풀과 대기열

### 핵심 개념

스레드 풀은 작업을 실행하는 스레드를 재사용하고 동시 실행 자원을 관리합니다. 대기열은 바로 실행하지 못한 작업을 보관합니다. 풀을 사용한다고 작업 처리 속도가 무조건 빨라지는 것은 아닙니다.

| 설정 | 의미 |
| --- | --- |
| corePoolSize | 새 작업을 받을 때 우선적으로 스레드를 생성하는 기준 |
| maximumPoolSize | 생성할 수 있는 풀 스레드 수의 상한 |
| 대기열 용량 | 실행 전 대기시킬 수 있는 작업 수 |
| 거절 정책 | 종료 상태나 포화로 작업을 받을 수 없을 때의 처리 |

### ThreadPoolExecutor가 작업을 받는 흐름

1. 풀 스레드 수가 corePoolSize보다 작으면 새 스레드로 실행을 시도합니다.
2. 그 이상이면 대기열에 넣는 것을 시도합니다.
3. 대기열에 넣을 수 없으면 maximumPoolSize까지 스레드 생성을 시도합니다.
4. 실행·대기가 불가능하거나 풀이 종료 상태라 작업을 받을 수 없으면 거절 정책을 적용합니다.

즉 corePoolSize 이후 무조건 최대 스레드 수부터 채우는 것은 아닙니다. 사실상 무제한인 대기열을 사용하면 작업이 계속 쌓이고, 일반적으로 corePoolSize를 넘겨 스레드를 늘리지 않아 maximumPoolSize를 크게 바꿔도 효과가 없을 수 있습니다.

### 코드 예시

아래 숫자는 동작을 설명하는 학습용 설정이며 운영 권장값이 아닙니다.

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;

ThreadPoolExecutor executor = new ThreadPoolExecutor(
        4,
        4,
        0L,
        TimeUnit.MILLISECONDS,
        new ArrayBlockingQueue<>(20),
        new ThreadPoolExecutor.AbortPolicy()
);
```

작업이 완료되지 않아 실행 스레드 4개와 대기 공간 20개가 모두 찬 상태에서는 추가 제출이 거절될 수 있습니다. `AbortPolicy`는 `RejectedExecutionException`을 던집니다. 실행 상태가 변하므로 단순한 누적 제출 건수만으로 거절 시점을 단정하지 않습니다.

애플리케이션 종료 시에는 풀도 정리해야 합니다. `shutdown()`은 새 작업을 받지 않고 기존 작업을 처리하도록 종료를 시작하며, 호출 자체가 모든 작업 완료를 기다리는 것은 아닙니다.

### CPU·메모리는 정상인데 느린 상황과 연결하기

1. 작업의 제출 시각·실행 시작·외부 호출 시작과 종료·작업 완료를 나누어 기록합니다.
2. 풀 크기, 활성 작업 수, 대기열 길이, 거절 수와 완료율을 같은 시간대에 비교합니다.
3. 작업들이 외부 응답·DB 연결·락 중 무엇을 기다리는지 로그·트레이스·스레드 덤프로 확인합니다.
4. 외부 서비스 지연이라면 연결·응답 타임아웃, 동시 호출 한도와 실패 처리부터 함께 검토합니다.
5. 풀을 늘리면 하위 시스템에 부하가 몰릴 수 있고, 대기열만 늘리면 대기 시간과 메모리 점유가 늘 수 있으므로 실제 지연과 처리량을 비교합니다.

거절된 작업은 업무에 맞게 실패 응답·제한된 재시도·별도 작업 저장 등을 설계합니다. 결제처럼 중복 처리에 민감한 작업은 재시도 시 중복 실행도 고려합니다.

스레드 풀에서 `ThreadLocal`을 사용하면 같은 스레드가 다음 작업에도 재사용될 수 있습니다. 요청별 값을 보관했다면 작업 종료 시 `finally`에서 `remove()`하는 등 정리 방법을 확인합니다.

### 참고 자료

- [Java ThreadPoolExecutor · 실행·대기·거절 규칙](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)
- [Java ExecutorService · 종료 관리](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html)
- [Java ThreadLocal](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ThreadLocal.html)

## 확인 범위

공식 Java 명세와 API 문서를 참고해 개념을 정리했습니다. 코드와 장애 상황은 학습용 예시이며, 코드 실행·동시성 테스트·성능 측정은 수행하지 않았습니다. 실제 프로젝트에서 구현하거나 장애를 해결한 경험으로 표현하지 않습니다. 면접 질문과 답변·꼬리 질문·AI 참고 답변·복습 기록은 연결한 Discussion에 남깁니다.
