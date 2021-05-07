### Pod내부에서 에러가 발생할 때 취할 수 있는 전략
* Abort and Restart - 기본
* Resume (내부에에서 error를 흡수)
* Abort and Restart 2 - 에러가 발생하면 내부에서 명시적으로 Process를 종료시켜 Restart를 유도

어떤 전략이 적합한지는 service의 특성에 따라서 결정.

### Readiness and Liveness probe

예시) Rabbitmq애 의존하는 서비스들의 restart전략
* Readiness: Rabbitmq가 available일 때 200을 return
* Liveness: Rabbitmq가 unavailable일 때 error status를 return

Rabbitmq에 문제가 생겼을때 crash loop back을 방지 가능

### Tracing Microservice with CID
* 특정 request의 전체 흐름을 추적하기 위해 CID를 붙여서 relay를 시킨다
* 문제가 생기면 CID로 추적이 가능
* https://zipkin.io 등으로 시각화도 가능

### Circuit Breaker Pattern for fault tolerance
* 서비스에서 문제가 발생했을시 circuit breaker가 서비스로의 흐름을 차단
* circuit breaker측에서 서비스가 복구되는걸 체크하여 복구가 완료되면 자동으로 복구
