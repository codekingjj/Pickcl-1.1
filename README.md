# Pickcl 1.1

> Pickcl 웹 서버의 구조와 운영 안정성을 개선한 리뉴얼 버전

![Java](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?logo=springboot&logoColor=white) ![Flyway](https://img.shields.io/badge/Flyway-DB%20Migration-CC0200?logo=flyway&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-Session-DC382D?logo=redis&logoColor=white)

## Overview

Pickcl 1.1은 기존 서비스 경험을 바탕으로 웹 백엔드의 인증, 데이터 변경 관리, 문서 처리와 외부 인프라 연동을 재정비한 프로젝트입니다.

## Architecture

```mermaid
flowchart LR
 CLIENT[Web Client] --> API[Spring Boot Web API]
 API --> SECURITY[Spring Security / JWT]
 API --> DB[(MySQL)]
 API --> REDIS[(Redis)]
 API --> S3[(AWS S3)]
 FLYWAY[Flyway] --> DB
```

## Backend Highlights

- Spring Boot 4 기반 웹 API와 Spring Security + JWT
- Flyway 데이터베이스 버전 관리
- Redis 세션 저장소와 JPA 도메인 모델
- AWS S3 파일 관리와 PDF 처리
- 알림톡 등 외부 메시징 연동 구조

> 운영 환경 파일과 외부 서비스 인증정보는 포함하지 않습니다.

Designed and developed by **codekingjj · Server Developer**
