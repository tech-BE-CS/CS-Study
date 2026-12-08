# Web

HTTP 기반 요청과 응답, API 설계, 웹 서버와 웹 애플리케이션 서버 등 웹 분야의 학습 자료를 모읍니다.

## 학습 목차

### HTTP Method 및 멱등성

- [GET과 POST는 요청의 목적과 의미에서 어떻게 다른가요? 데이터를 조회하는 API를 POST로 구현할 수도 있다면, 어떤 이유로 선택할 수 있고 무엇을 고려해야 하나요?](./get-vs-post.md)
- [PUT과 PATCH는 리소스를 수정하는 방식에서 어떻게 다른가요? 요청에 일부 필드가 포함되지 않았을 때 각 API가 이를 어떻게 해석해야 하는지 설명해주세요.](./put-vs-patch.md)
- [멱등성이란 무엇이며, 같은 요청을 여러 번 보냈을 때 무엇이 같아야 하나요? 첫 번째 DELETE 요청과 두 번째 DELETE 요청의 응답 상태 코드가 달라도 멱등하다고 할 수 있나요?](./idempotency.md)
- [HTTP 메서드를 PUT이나 DELETE로 지정하는 것만으로 멱등성이 보장되나요?](./method-idempotency-guarantee.md)

### HTTP 상태 코드 및 오류 처리

- [200, 202, 201, 204는 각각 어떤 상황에서 사용하는 것이 적절한가요?](./success-status-codes.md)
- [HTTP의 4xx와 5xx 상태 코드는 어떤 기준으로 구분하나요? 요청 값이 잘못된 경우와 서버 내부 의존 시스템에 장애가 발생한 경우를 클라이언트에 어떻게 전달해야 하나요?](./client-vs-server-errors.md)
- [HTTP 상태 코드 외에 응답 본문으로 오류 정보를 전달하는 이유는 무엇인가요? 클라이언트가 오류 종류를 구분하고 사용자에게 적절히 안내하려면 어떤 정보를 제공해야 하나요?](./error-response-body.md)

### REST API 설계 및 데이터 전달

- [프로그램 내부의 객체를 HTTP로 전달하려면 직렬화가 필요한 이유는 무엇인가요?](./serialization.md)
- [API를 리소스 중심으로 설계한다는 것은 어떤 의미인가요?](./resource-oriented-api.md)
- [주문 취소나 게시글 발행처럼 업무상의 동작을 표현하는 API는 어떻게 설계할 수 있나요?](./action-api-design.md)
- [요청 데이터를 path variable, query parameter, request body에 담는 것은 각각 어떤 차이가 있나요? 특정 게시글의 식별자, 목록의 검색 조건, 새 게시글의 내용을 어디에 담을지 이유와 함께 설명해주세요.](./request-data-placement.md)
- [Offset 기반 페이지네이션과 Cursor 기반 페이지네이션은 어떻게 다른가요? 조회 도중 데이터가 추가되거나 삭제되는 상황과 특정 페이지로 바로 이동해야 하는 상황에서 각각 어떤 장단점이 있나요?](./pagination.md)

### HTTP 버전 및 연결 관리

- [HTTP 요청마다 새로운 연결을 만드는 것과 기존 연결을 재사용하는 것은 어떤 차이가 있나요?](./connection-reuse.md)
- [HTTP/1.1, HTTP/2, HTTP/3의 차이를 설명해주세요.](./http-versions.md)

### HTTP 및 HTTPS

- [HTTP와 HTTPS는 어떻게 다른가요?](./http-vs-https.md)

### 웹 서버·WAS 및 라우팅

- [\[BE\] 웹 서버와 애플리케이션 서버는 각각 어떤 역할을 하나요?](./web-server-vs-was.md)

<!-- 질문 파일은 이 폴더에 질문 하나당 파일 하나로 추가합니다. 작성 방법은 CONTRIBUTING.md를 참고하세요. -->

[메인 README로 돌아가기](../README.md)
