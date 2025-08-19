## 🚀 공용 백엔드 서버 구축 프로젝트 일지

**프로젝트 목표**: 각 개발자 PC의 `localhost` 환경에서 개별적으로 실행되던 MSA(Microservice Architecture)를, 팀원 모두가 함께 사용할 수 있는 하나의 공용 개발 서버로 이전하여 개발 효율과 협업 능력을 극대화한다.

---

### ## 1일차: 목표 설정 및 Docker 환경 준비

- **현황 분석**: MSA(config, discovery, gateway, user, news)가 각자 로컬 환경에서 구동되고 있어, 팀원 간의 API 테스트 및 버전 관리에 어려움이 있음을 확인.
- **솔루션 결정**: 지급받은 사내 노트북을 공용 서버 PC로 활용하고, **Docker**와 **Docker Compose**를 이용해 모든 서비스를 컨테이너 환경에서 관리하기로 결정.
- **1차 목표 달성**: 서버 PC에 Docker Desktop을 성공적으로 설치하고, `docker --version` 명령어로 설치를 확인함.

---

### ## 2일차: 서비스 이미지화 및 오케스트레이션

- **Dockerfile 작성**: 모든 스프링 부트 기반 마이크로서비스(`config-server`, `discovery-service` 등)에 대해, 실행 가능한 이미지를 생성하기 위한 표준 `Dockerfile`을 작성하고 각 프로젝트에 배치함.
- **Docker Compose 설계**:
    - 모든 서비스를 한 번에 실행, 중지, 재시작할 수 있도록 프로젝트 최상위에 `docker-compose.yml` 파일 작성.
    - 서비스 간 통신을 위해 `discovery-service`, `config-server` 등 서비스 이름을 호스트 주소처럼 사용할 수 있도록 Docker의 가상 네트워크(`msa-network`)를 구성.
    - 민감한 정보(DB 접속 정보, JWT 시크릿 키 등)를 Git에 올리지 않기 위해, `.env` 파일을 활용하여 환경 변수로 주입하는 방식을 채택.

---

### ## 3일차: 문제 해결 및 디버깅 (핵심 과정)

`docker-compose up` 명령어로 첫 실행을 시도했으나, `config-server`와 `discovery-service`를 제외한 나머지 서비스들이 실행되지 않는 문제 발생. 길고 복잡한 디버깅 과정을 거침.

- **1차 원인 (설정 파일 누락)**: `docker logs`로 로그를 분석한 결과, 서비스들이 Config 서버로부터 설정 파일(`yml`)을 전혀 받아오지 못하고 있음을 확인 (`propertySources: []`).
- **2차 원인 (Config 서버 설정 오류)**: Config 서버가 Git 레포지토리의 `develop` 브랜치나 `config/config-files` 폴더를 제대로 바라보지 못하는 문제를 `default-label`과 `search-paths` 설정을 수정하여 해결.
- **3차 원인 (버전 및 의존성 문제)**: `build.gradle`에 존재하지 않는 Spring 버전이 명시되어, `spring-cloud-starter-bootstrap` 등 필수 의존성들이 제대로 동작하지 않는 문제를 발견하고 올바른 최신 안정화 버전으로 수정.
- **4차 원인 (네트워크 및 방화벽)**: 서버 외부에서 접속이 안 되는 문제를 `ping` 테스트로 진단. 범인이 서버 PC의 **방화벽**임을 확인하고, Eureka(8761)와 Gateway(8000) 포트에 대한 인바운드 규칙을 허용하여 해결.
- **최종 원인 (서비스 시작 순서 경쟁)**: `depends_on`만으로는 서비스가 완전히 준비될 때까지 기다리지 못해 발생하는 `Connection refused` 오류를 최종 원인으로 진단.

---

### ## 4일차: Health Check 도입 및 안정화

- **Health Check 적용**: `docker-compose.yml`에 `healthcheck` 기능을 도입. `config-server`와 `discovery-service`가 `/actuator/health` 엔드포인트를 통해 자신의 준비 상태를 알리도록 설정.
- **의존성 대기**: 다른 모든 클라이언트 서비스들이 `depends_on`에 `condition: service_healthy` 옵션을 추가하여, 인프라 서비스들이 완전히 준비될 때까지 기다렸다가 시작하도록 수정.
- **현재 상태**: `config-server`의 로그를 통해, `healthcheck`에 필요한 Actuator 의존성 또는 설정이 누락되어 `healthcheck` 자체가 실패하고 있음을 마지막으로 확인.
