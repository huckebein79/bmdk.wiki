### Independent microservices
* 배포 CI/CD를 각 microservice마다 독립적으로 이뤄질 필요가 있음
* Repository 및 CI/CD를 각각 분리
* meta-repository등의 도입으로 mono/separated의 이점을 모두 취득하는 것도 검토

### Security
* Trust model: Gateway의 auth만 통과하면 내부 서비스는 노 인증
* No Trust model: 모든 microservices의 통신간에 인증을 도입

### Refactoring to microservices
* 정말로 microservice의 도입이 필요한지부터 검토
* Domain Driven Design기반으로 planning
* monolithic에서 micro로 옮기는 과정에서 automation을 도입 (test, CI/CD)
* 지리하지만 꾸준한 작업이 필요 (완벽할 필요는 없다)
