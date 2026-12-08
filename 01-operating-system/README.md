# 운영체제

프로세스와 스레드, 동기화, 메모리 관리, 파일 시스템 등 운영체제 분야의 학습 자료를 모읍니다.

## 학습 목차

### 프로세스 및 스레드

- [프로세스와 스레드는 어떻게 다르며, 각각 어떤 메모리 영역을 독립적으로 사용하거나 공유하나요?](./process-vs-thread.md)

### 커널·시스템 콜 및 파일 디스크립터

- [사용자 영역과 Kernel 영역의 차이는 무엇인가요?](./user-space-vs-kernel-space.md)
- [File Descriptor가 무엇인가요?](./file-descriptor.md)

### 메모리 관리

- [Virtual Memory가 무엇인가요?](./virtual-memory.md)
- [Memory 부족으로 서버가 죽었다면 어떻게 확인할 건가요?](./out-of-memory-troubleshooting.md)

### 동시성 및 동기화

- [동시성과 병렬성은 어떻게 다른가요?](./concurrency-vs-parallelism.md)
- [두 작업이 같은 값을 읽고 각각 1을 더해 저장했는데, 최종 값은 2가 아닌 1만 증가했습니다. 어떤 실행 순서에서 이런 경쟁 상태가 발생하며, 읽기·수정·저장을 하나의 원자적인 동작으로 처리한다는 것은 무슨 의미인가요?](./race-condition.md)
- [많은 작업을 동시에 실행하면 항상 전체 처리 시간이 줄어드나요?](./limits-of-concurrency.md)

### 임계 구역 및 데드락

- [Deadlock은 어떻게 발생하나요?](./deadlock.md)
- [임계 구역이란 무엇이며, 어떤 코드를 임계 구역으로 보호해야 하나요?](./critical-section.md)

### 동기·비동기 및 블로킹

- [Blocking / Non-Blocking, Sync / Async의 차이를 설명해주세요.](./blocking-and-async.md)
- [네트워크 응답을 기다리는 작업과 큰 데이터를 계산하는 작업은 실행 자원을 사용하는 방식에서 어떻게 다른가요?](./io-bound-vs-cpu-bound.md)

### 비동기 작업 제어

- [서로 독립적인 두 API의 응답이 모두 필요합니다. 요청을 하나씩 시작하고 완료를 기다리는 방식과 두 요청을 먼저 시작한 뒤 함께 기다리는 방식은 어떤 차이가 있나요?](./parallel-api-calls.md)
- [비동기 작업을 시작하는 코드를 예외 처리 구문으로 감쌌지만, 나중에 발생한 오류는 잡히지 않았습니다. 왜 이런 일이 생길 수 있으며, 비동기 작업의 실패를 호출한 쪽에 어떻게 전달해야 하나요?](./async-exception-handling.md)
- [비동기 작업에 제한 시간을 두고 실패로 처리했지만, 실제 작업은 이후에도 계속 실행되었습니다. 타임아웃으로 결과를 기다리는 것을 중단하는 것과 실제 작업을 취소하는 것은 어떻게 다른가요?](./timeout-vs-cancellation.md)

### Linux 성능 분석

- [Linux에서 CPU가 100%라면 어떻게 확인할 건가요?](./linux-cpu-troubleshooting.md)

<!-- 질문 파일은 이 폴더에 질문 하나당 파일 하나로 추가합니다. 작성 방법은 CONTRIBUTING.md를 참고하세요. -->

[메인 README로 돌아가기](../README.md)
