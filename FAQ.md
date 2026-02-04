# FAQ - 자주 묻는 질문

팀원들이 자주 묻는 질문과 답변입니다.

## 🛠️ 환경 설정

### Q: MySQL 연결이 안 됩니다

**A:** 다음을 확인하세요:
1. MySQL 서비스가 실행 중인가요? `mysql.server status`
2. `application.yml`의 비밀번호가 맞나요?
3. 데이터베이스 `petmatch_db`가 생성되어 있나요?

### Q: JDK 버전 문제

**A:** 프로젝트는 JDK 21을 사용합니다:
```bash
java -version
# 결과: openjdk version "21.0.x"
```

### Q: npm install 실패

**A:** 캠시 삭제 후 재시도:
```bash
rm -rf node_modules package-lock.json
npm cache clean --force
npm install
```

## 🤝 Git 문제

### Q: Merge conflict가 발생했어요

**A:** [[Git 충돌 해결]](Git-Conflict-Resolution) 가이드를 참고하세요.

### Q: main 브랜치를 삭제했어요

**A:** 당황하지 마세요:
```bash
git checkout main
git pull origin main
```

### Q: 커밋 메시지를 잘못 썼어요

**A:** 아직 push하지 않았다면:
```bash
git commit --amend -m "새로운 메시지"
```

## 🚀 빌드 & 실행

### Q: Gradle 빌드 실패

**A:** Gradle 캠시 삭제:
```bash
rm -rf ~/.gradle/caches
./gradlew clean build
```

### Q: 포트가 이미 사용 중이라고 나와요

**A:** 프로세스 종료:
```bash
# Mac/Linux
lsof -ti:8080 | xargs kill -9

# Windows
netstat -ano | findstr :8080
taskkill /PID <PID> /F
```

### Q: CORS 에러

**A:** 백엔드 `SecurityConfig.java`에서 CORS 설정 확인

## 📈 커밋 & PR

### Q: PR을 어떻게 만드나요?

**A:** [[PR 체크리스트]](PR-Checklist)를 확인하세요.

### Q: 리뷰어가 변경 요청했어요

**A:** 코드 수정 후:
```bash
git add .
git commit -m "fix: apply review feedback"
git push origin feature/branch-name
```

## 🐛 에러 해결

### Q: 500 Internal Server Error

**A:** 백엔드 로그를 확인하세요:
```bash
tail -f backend/logs/application.log
```

### Q: 404 Not Found

**A:** API 경로를 확인하세요:
- [[API 명세]](API-Specification)
- [[에러 코드 사전]](Error-Code-Reference)

추가 질문은 팀 채널에서 물어보세요!