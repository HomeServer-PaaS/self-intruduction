# Self Introduction

Java와 Spring Boot로 만든 개인 소개 및 포트폴리오 웹 애플리케이션입니다. JSP 페이지에서 소개와 이력을 확인할 수 있고, GitHub Actions가 WAR와 컨테이너 이미지를 빌드해 GitOps 저장소의 배포 이미지 태그를 갱신합니다.

## 기술 스택

- Java 21
- Spring Boot 4.1.3-SNAPSHOT
- Gradle (Groovy DSL)
- Spring MVC, Spring Security
- JSP, 내장 Tomcat Jasper
- Spring Data JDBC, H2 인메모리 데이터베이스
- Docker (Eclipse Temurin 21 JRE)
- GitHub Actions, GitHub Container Registry (GHCR)

Lombok과 Spring Boot DevTools를 개발 의존성으로 사용합니다. 데이터베이스는 현재 H2 인메모리 설정입니다.

## 주요 화면

| 경로 | 설명 |
| --- | --- |
| `/` | 자기소개 포트폴리오 홈 |
| `/history` | 경력 및 이력 |
| `/hello` | 간단한 응답 확인용 엔드포인트 |

## 디렉토리 구조

```text
.
├── .github/workflows/
│   └── deploy.yaml                  # 빌드, GHCR 업로드, GitOps 이미지 갱신
├── gradle/wrapper/                  # Gradle Wrapper
├── src/
│   ├── main/
│   │   ├── java/com/example/demo/   # Spring Boot 앱, 컨트롤러, 보안 설정
│   │   ├── resources/
│   │   │   ├── static/css/          # 정적 스타일시트
│   │   │   └── application.properties
│   │   └── webapp/WEB-INF/jsp/      # JSP 화면
│   └── test/java/com/example/demo/  # 자동화 테스트
├── .dockerignore
├── .gitignore
├── Dockerfile
├── build.gradle
├── gradlew
└── settings.gradle
```

## 로컬 실행

JDK 21이 설치된 환경에서 프로젝트 디렉토리에서 실행합니다.

```bash
./gradlew bootRun
```

서버는 기본적으로 `http://localhost:8080`에서 실행됩니다.

실행형 WAR를 빌드하려면 다음 명령을 사용합니다.

```bash
./gradlew clean bootWar
```

산출물은 `build/libs/`에 생성됩니다.

## 컨테이너 및 배포

Dockerfile은 빌드된 WAR를 Eclipse Temurin 21 JRE 이미지에서 실행하며, 컨테이너 프로세스는 전용 비 root 사용자로 동작합니다.

`main` 브랜치에 push하면 GitHub Actions가 다음 작업을 수행합니다.

1. JDK 21로 `./gradlew clean bootWar` 실행
2. 이미지를 `ghcr.io/woonkim0413/self-introduction:<commit-sha>`로 빌드하고 GHCR에 업로드
3. `GITOPS_TOKEN`을 사용해 `woonkim0413/homeServer-gitops` 저장소의 배포 이미지 태그 갱신

배포 워크플로에 필요한 토큰은 GitHub 저장소의 Actions Secrets로 관리합니다. 토큰이나 개인 키를 소스 파일에 직접 기록하지 마세요.

## 설정 및 민감 정보

기본 개발 설정은 `src/main/resources/application.properties`에 있습니다. 로컬 전용 값은 환경 변수 또는 Git에서 제외되는 로컬 설정 파일로 관리하세요. `.env.example`에는 실제 비밀번호, 토큰, 키를 넣지 않습니다.
