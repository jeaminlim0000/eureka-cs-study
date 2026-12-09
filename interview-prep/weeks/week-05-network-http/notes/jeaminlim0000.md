# 면접 5주차 · 재민 (@jeaminlim0000)

[5회차 안내](https://github.com/jeaminlim0000/eureka-cs-study/issues/60)

공통 주제 세 개를 정리한 학습용 개념 노트입니다. 예시는 실제 프로젝트 경험이나 장애 기록을 뜻하지 않습니다.

## 주제 1 · DNS·TCP·TLS와 HTTPS 요청 흐름

### 핵심 개념

- DNS는 도메인 이름에 대응하는 주소 등의 정보를 조회하는 시스템입니다. 캐시된 응답은 TTL에 따라 재사용할 수 있습니다.
- TCP는 연결을 맺고, 손실된 데이터의 재전송과 순서 있는 바이트 전달을 제공합니다.
- TLS는 서버 신원을 확인하고 통신의 기밀성과 무결성을 보호합니다.
- HTTP는 메서드, 대상 경로, 헤더와 본문을 사용해 요청·응답의 의미를 표현합니다.

### 동작 원리

HTTP/1.1 또는 HTTP/2에서 새 HTTPS 연결을 만들면, 주소 조회 → TCP 연결 → TLS 협상과 인증서 검증 → HTTP 요청·응답 순서로 이해할 수 있습니다. DNS 캐시나 기존 연결을 재사용하면 일부 과정이 생략됩니다. HTTP/3는 QUIC을 사용하므로 TCP 연결을 전제로 한 순서와 구분합니다.

인증서 검증에서는 신뢰 가능한 인증서 체인, 유효 기간, 요청한 호스트 이름과 인증서의 SAN에 기록된 이름의 일치 등을 확인합니다. DNS가 올바른 IP를 반환해도 인증서 이름이 다르면 TLS 검증이 실패할 수 있습니다.

첫 호출 5초, 다음 호출 200ms, 애플리케이션 처리 30ms라는 정보만으로 원인을 확정할 수 없습니다. 브라우저의 DNS·연결·TLS·응답 대기·다운로드 시간과 프록시 및 서버 로그를 같은 요청 기준으로 비교합니다. 응답 대기 시간에는 서버 처리 외의 대기나 전송 시간도 포함될 수 있습니다.

### 코드 또는 예시

Python 표준 라이브러리로 서버 인증서를 검증하며 TLS 연결을 만드는 예시입니다. `api.example.com`은 설명용 주소이며 실제 실행 시 확인하려는 HTTPS 호스트로 바꿉니다.

```python
import socket
import ssl

host = "api.example.com"
context = ssl.create_default_context()

with socket.create_connection((host, 443), timeout=5) as tcp_socket:
    with context.wrap_socket(tcp_socket, server_hostname=host) as tls_socket:
        certificate = tls_socket.getpeercert()
        print("인증서 호스트", certificate.get("subjectAltName"))
        print("만료 시각", certificate.get("notAfter"))
```

`server_hostname`은 SNI와 호스트 이름 검증에 사용됩니다. 인증서 오류가 나면 접속 호스트, 인증서 이름·만료 시각·체인, TLS를 종료하는 프록시의 인증서 설정을 확인합니다.

### 참고 자료

- [RFC 1034 · DNS](https://www.rfc-editor.org/rfc/rfc1034.html)
- [RFC 9293 · TCP](https://www.rfc-editor.org/rfc/rfc9293.html)
- [RFC 8446 · TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)
- [RFC 9525 · TLS 서비스 신원 검증](https://www.rfc-editor.org/rfc/rfc9525.html)
- [RFC 9114 · HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html)
- [Python ssl · 기본 검증 설정](https://docs.python.org/3/library/ssl.html#ssl.create_default_context)

## 주제 2 · HTTP 메서드·상태 코드·멱등성

### 핵심 개념

- GET은 표현 조회, POST는 대상 리소스에 처리 요청, PUT은 대상 리소스의 표현 생성·교체, DELETE는 대상 리소스와 현재 기능의 연결 제거에 사용합니다.
- 안전성은 요청한 의미가 서버 상태를 변경하는지, 멱등성은 같은 요청을 여러 번 수행했을 때 의도한 서버 효과가 한 번 수행한 것과 같은지를 뜻합니다.
- GET·PUT·DELETE는 멱등적이며 POST는 기본적으로 멱등성을 보장하지 않습니다. 응답 코드가 매번 같아야 멱등적인 것은 아닙니다.
- 200은 성공, 201은 생성, 204는 본문 없는 성공, 400은 잘못된 요청, 401은 유효한 인증 자격 부족, 403은 처리 거부, 404는 대상 부재 또는 존재 비공개, 409는 현재 상태와 충돌을 표현할 때 사용합니다.

### 동작 원리

클라이언트의 타임아웃은 서버 처리 실패를 확정하지 않습니다. 쓰기 요청을 재시도할 때는 같은 작업을 식별하는 키, 저장소의 유일성 제약, 처리 결과 재사용과 동시 요청 처리 방식을 함께 설계합니다.

캐시 재검증에서는 서버가 응답의 버전을 나타내는 ETag를 전달하고, 클라이언트가 다음 GET의 `If-None-Match`에 그 값을 보냅니다. 표현이 같다면 서버는 본문 없이 304를 반환할 수 있습니다. 달라졌다면 새 본문과 ETag를 반환합니다. 캐시는 304의 메타데이터를 반영하고 저장한 본문을 재사용합니다.

`no-cache`는 저장 후 재사용 전에 검증하도록 요구합니다. `no-store`는 저장을 금지합니다. 사용자별 응답은 공용 캐시에 섞이지 않도록 캐시 정책과 캐시 키를 함께 확인합니다.

### 코드 또는 예시

상품 정보 조회에 대한 학습용 HTTP 메시지입니다. 각 코드 블록은 별개의 요청 또는 응답입니다.

```http
GET /products/42 HTTP/1.1
Host: api.example.com
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: private, no-cache
ETag: "product-42-v1"

{"id":42,"price":10000}
```

```http
GET /products/42 HTTP/1.1
Host: api.example.com
If-None-Match: "product-42-v1"
```

```http
HTTP/1.1 304 Not Modified
Cache-Control: private, no-cache
ETag: "product-42-v1"
```

수신한 304 원본 응답에는 JSON 본문이 없으므로, 직접 작성한 HTTP 클라이언트는 저장한 본문을 재사용하는 처리가 필요합니다. 브라우저가 자체 캐시 재검증을 수행한 경우에는 애플리케이션 코드에 저장된 표현을 반영해 전달할 수 있으므로 관찰하는 계층을 구분합니다.

### 참고 자료

- [RFC 9110 · HTTP 의미와 조건부 요청](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 9111 · HTTP 캐싱과 재검증](https://www.rfc-editor.org/rfc/rfc9111.html)
- [MDN · 304 Not Modified](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/304)

## 주제 3 · 인증·인가와 쿠키·세션·JWT

### 핵심 개념

- 인증은 요청자의 신원을 확인하고, 인가는 그 요청자가 해당 작업과 리소스에 접근할 수 있는지 확인합니다.
- 쿠키는 브라우저가 조건에 맞는 요청에 값을 전달하는 저장·전송 수단입니다. 세션 ID나 JWT를 쿠키에 담을 수 있습니다.
- 서버 세션은 서버가 로그인 상태를 보관하고 세션 ID로 조회하는 방식입니다.
- JWT는 클레임을 담는 토큰 형식입니다. 서명된 JWT의 내용은 인코딩을 풀어 읽을 수 있으므로 비밀 데이터를 그대로 넣지 않습니다.

### 동작 원리

서버 세션 방식은 쿠키로 전달받은 ID로 세션을 조회하고, 그 사용자에게 접근 권한이 있는지 확인합니다. 로그아웃에서는 서버 세션을 무효화하고 같은 이름·범위의 쿠키를 만료시킵니다.

JWT 방식에서는 검증 라이브러리로 허용한 알고리즘과 키를 사용해 서명 및 필요한 클레임을 검증합니다. 발급자·대상·만료 같은 조건을 확인한 뒤 리소스별 인가를 수행합니다.

클라이언트에서 JWT를 삭제해도 복사된 액세스 토큰이 자동으로 무효화되지는 않습니다. 짧은 유효 기간과 서버의 리프레시 토큰 폐기로 노출 시간을 제한할 수 있고, 즉시 거부가 필요하면 토큰 식별자 등의 폐기 상태를 요청마다 확인하는 설계를 고려합니다. 액세스 토큰 폐기와 새 토큰 발급 차단의 효과를 구분합니다.

쿠키의 `Secure`는 HTTPS 전송을, `HttpOnly`는 JavaScript의 쿠키 접근 제한을, `SameSite`는 사이트 간 전송 조건을 제어합니다. 쿠키를 자동으로 보내는 인증 방식에서는 CSRF 방어도 확인합니다. CORS는 브라우저가 다른 출처 응답을 읽도록 허용하는 규칙이며 서버의 인증·인가와 함께 적용됩니다.

### 코드 또는 예시

로그아웃 시 쿠키를 만료시키는 HTTP 응답 예시입니다. 실제 서버는 먼저 세션 저장소의 해당 세션을 무효화해야 합니다. `Path`는 기존 쿠키와 같은 범위를 사용합니다.

```http
HTTP/1.1 204 No Content
Set-Cookie: SESSION=; Max-Age=0; Path=/; Secure; HttpOnly; SameSite=Lax
```

다음은 서명·발급자·대상 검증이 끝난 클레임을 받았다고 가정한 만료·폐기 검사 예시입니다. 실제 서비스의 JWT 검증 전체 과정은 사용하는 라이브러리와 인증 계층에서 처리합니다.

```python
def access_allowed(claims, now_seconds, revoked_ids):
    expires_at = claims.get("exp")
    token_id = claims.get("jti")
    return (
        isinstance(expires_at, (int, float))
        and now_seconds < expires_at
        and isinstance(token_id, str)
        and token_id not in revoked_ids
    )

claims = {"sub": "user-7", "exp": 2000, "jti": "token-7"}
print(access_allowed(claims, 1000, set()))  # True
print(access_allowed(claims, 1000, {"token-7"}))  # False
print(access_allowed(claims, 2000, set()))  # False
```

이 예시는 모든 액세스 토큰에 `jti`를 부여하는 애플리케이션 정책을 가정합니다. JWT 규격에서 `jti` 자체는 선택 항목입니다.

### 참고 자료

- [RFC 7519 · JWT와 exp·jti](https://www.rfc-editor.org/rfc/rfc7519.html)
- [RFC 8725 · JWT 검증 지침](https://www.rfc-editor.org/rfc/rfc8725.html)
- [OWASP · 세션 관리](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [MDN · Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
- [MDN · CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)

## 확인 기록

Python 코드 두 개의 구문을 확인했고, 만료·폐기 예시의 결과가 `True / False / False`임을 실행 확인했습니다. TLS 외부 연결, HTTP 서버·브라우저 캐시, 실제 토큰 발급·폐기의 통합 동작은 실행 확인하지 않았습니다.
