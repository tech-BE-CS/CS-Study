# Message Queue

비동기 메시징, 메시지 전달과 처리, 메시지 브로커 등 메시지 큐 분야의 학습 자료를 모읍니다.

## 학습 목차

### 메시지 큐의 개념 및 구조

- [\[BE\] 회원가입 과정에서 안내 이메일을 발송하려고 합니다. 이메일 발송이 끝날 때까지 요청 안에서 기다리는 방식과 백그라운드 작업으로 분리하는 방식은 응답 시간과 실패 처리에서 어떻게 다른가요?](./background-job.md)
- [Message Queue는 왜 사용하나요?](./why-message-queue.md)
- [메시징 시스템에서 생산자(Producer), 브로커(Broker), 소비자(Consumer)는 각각 어떤 역할을 하나요?](./producer-broker-consumer.md)
- [여러 소비자가 작업을 나누어 처리하는 작업 큐와 여러 구독자가 같은 이벤트를 각각 받는 Pub/Sub 방식은 어떻게 다른가요?](./work-queue-vs-pubsub.md)
- [Kafka와 일반 Message Queue의 차이는 무엇인가요?](./kafka-vs-message-queue.md)

### ACK·전달 보장 및 메시지 유실

- [RabbitMQ의 발행 확인(Publisher Confirm)과 소비자 처리 확인(Consumer Acknowledgement)은 각각 무엇을 확인하기 위한 기능인가요?](./publisher-confirm-vs-consumer-ack.md)
- [RabbitMQ의 Classic Queue에서 큐의 durable 설정과 메시지의 persistent 설정은 각각 무엇을 의미하나요?](./durable-and-persistent.md)
- [메시징 시스템의 At-most-once, At-least-once, Exactly-once 보장은 무엇을 의미하나요?](./delivery-guarantees.md)

### 중복 처리·재시도 및 DLQ

- [주문 완료 메시지가 다시 전달되어 같은 주문에 포인트가 두 번 적립되었습니다. 소비자를 멱등하게 만든다는 것은 무슨 의미이며, 이미 처리한 작업인지 무엇으로 판단할 수 있나요?](./idempotent-consumer.md)
- [메시지 처리 중 일시적인 DB 연결 실패가 발생한 경우와 메시지의 필수 값이 누락된 경우에 같은 재시도 정책을 적용해도 되나요?](./retry-policy.md)
- [반복해서 처리에 실패한 메시지를 DLQ(Dead Letter Queue)에 분리하는 이유는 무엇인가요? DLQ에 보냈다는 사실만으로 해당 작업의 실패가 해결되었다고 볼 수 있나요?](./dead-letter-queue.md)

### 메시지 순서 및 적체

- [같은 주문의 생성 메시지와 취소 메시지가 순서대로 큐에 들어갔습니다. 여러 소비자가 병렬로 처리할 때 실제 처리 완료 순서도 같다고 볼 수 있나요?](./message-ordering.md)
- [큐에 대기 중인 메시지가 계속 쌓이고 처리 지연이 커지고 있습니다. 원인을 좁히기 위해 어떤 지표를 확인해야 하나요?](./queue-backlog.md)

<!-- 질문 파일은 이 폴더에 질문 하나당 파일 하나로 추가합니다. 작성 방법은 CONTRIBUTING.md를 참고하세요. -->

[메인 README로 돌아가기](../README.md)
