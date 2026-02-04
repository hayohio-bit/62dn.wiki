# Project Overview

## 🐾 프로젝트 소개
**62dn 프로젝트**는 유기동물 입양과 임보 활동을 지원하는 **AI 기반 매칭 플랫폼**입니다.

### 핵심 목표
- 유기동물 보호소의 정보를 효율적으로 관리
- 입양자/임보자와 적합한 동물을 AI로 매칭
- 동물 복지 증진 및 입양률 향상
- 사용자 친화적 인터페이스 제공

## 📋 주요 기능

### 1. 동물 정보 관리
- 유기동물의 기본정보, 건강상태, 성향 관리
- 사진/비디오 업로드 및 태그 시스템
- 상태 추적 (입양 대기, 입양 완료, 질병치료중 등)

### 2. 사용자 프로필 및 매칭
- 입양자/임보자의 선호도 프로필 구성
- AI 알고리즘 기반 추천
- 매칭 이력 관리

### 3. 입양 신청 관리
- 입양/임보 신청서 작성
- 심사 및 승인 프로세스
- 계약서 생성 및 관리

### 4. 커뮤니티 기능
- 입양 후기/팁 공유
- Q&A 게시판
- 동물 관련 소식 공유

## 🛠️ 기술 스택

### Backend
- **Framework**: Spring Boot 3.4.2
- **Language**: Java 21
- **Database**: MySQL
- **Security**: Spring Security + JWT
- **API**: RESTful API with Swagger

### Frontend
- **Framework**: React 18.2
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Build Tool**: Vite
- **State Management**: Context API / Redux (planned)

### Infrastructure (Planned)
- **Deployment**: AWS EC2
- **CI/CD**: GitHub Actions
- **Container**: Docker
- **Monitoring**: CloudWatch

## 👥 팀 구성
- **총 4명**
  - Backend Lead: 유기동물 입양/임보 매칭 시스템 개발
  - Frontend Lead: 사용자 인터페이스 개발
  - DevOps/QA: 배포 및 테스트
  - PM: 프로젝트 관리 및 기획

## 📅 개발 일정
- **설계 단계**: 2026년 1월 - 기획, 아키텍처 설계
- **개발 단계**: 2026년 2월 - 3월, 핵심 기능 구현
- **테스트 단계**: 2026년 4월, QA 및 최적화
- **배포**: 2026년 5월 예정

## 📊 데이터베이스 스키마
총 **15개 테이블**로 구성:
- Users (사용자)
- Animals (동물)
- Adoptions (입양 신청)
- Matches (매칭 이력)
- etc.

자세한 사항은 [Database-Schema](./Database-Schema) 참조

## 🚀 시작하기
1. [개발 환경 설정](./Dev-Environment-Setup)
2. [Git 워크플로우 가이드](./GIT_WORKFLOW_GUIDE)
3. [첫 이슈 시작하기](./First-Issue-Guide)