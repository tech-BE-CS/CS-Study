# Spring

Spring Framework, Spring Boot, 의존성 관리, 웹 요청 처리와 트랜잭션 등 스프링 분야의 학습 자료를 모읍니다.

## 학습 목차

### IoC·DI 및 Bean

- [Spring을 사용하는 이유는 무엇인가요?](./why-spring.md)
- [Spring Bean의 생명주기를 설명해주세요.](./bean-lifecycle.md)

### Spring Boot

- [Spring Boot는 Spring과 무엇이 다른가요?](./spring-boot.md)

### Spring MVC·Filter 및 Interceptor

- [Spring MVC에서 HTTP 요청이 들어와 컨트롤러 메서드가 실행되기까지 어떤 과정이 진행되나요?](./spring-mvc-request-flow.md)
- [Servlet 필터와 Spring MVC 인터셉터는 요청 처리 과정의 어느 위치에서 동작하며, 어떤 차이가 있나요?](./filter-vs-interceptor.md)
- [Spring MVC에서 요청 DTO에 선언한 검증 조건을 적용하고, 검증 실패를 일관된 오류 응답으로 전달하려면 어떻게 구성해야 하나요?](./request-validation.md)

### 트랜잭션 및 Proxy

- [`@Transactional`은 어떻게 동작하나요?](./transactional-proxy.md)
- [하나의 업무에서 여러 Repository 메서드를 호출할 때, 각 메서드가 별도 트랜잭션으로 실행되는 경우와 서비스 메서드 전체를 하나의 트랜잭션으로 묶는 경우는 어떻게 다른가요?](./transaction-boundary-rollback.md)

### 서버 자원 관리

- [Spring 서버에서 요청이 갑자기 많아지면 어떤 자원이 먼저 문제가 될 수 있을까요?](./traffic-spike-bottleneck.md)

<!-- 질문 파일은 이 폴더에 질문 하나당 파일 하나로 추가합니다. 작성 방법은 CONTRIBUTING.md를 참고하세요. -->

[메인 README로 돌아가기](../README.md)
