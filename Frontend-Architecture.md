# 프론트엔드 아키텍처

## React 프로젝트 구조

```
src/
├── components/      # 재사용 가능한 컴포넌트
├── pages/           # 페이지 컴포넌트
├── hooks/           # 커스텀 훅
├── services/        # API 서비스
├── utils/           # 유틸리티 함수
├── types/           # TypeScript 타입 정의
└── assets/          # 정적 파일
```

## 기술 스택
- **Framework**: React 18.2
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Build Tool**: Vite
- **Routing**: React Router
- **HTTP Client**: Axios

## 컴포넌트 구조

### Atomic Design 패턴
- **Atoms**: Button, Input, Label
- **Molecules**: FormField, SearchBar
- **Organisms**: AnimalCard, UserProfile
- **Templates**: Layout, DashboardTemplate
- **Pages**: Home, AnimalList, UserDashboard

## 상태 관리
- Context API 사용
- 사용자 인증 상태
- 테마 설정

## API 연동
```typescript
const fetchAnimals = async () => {
  const response = await axios.get('/api/animals');
  return response.data;
};
```

자세한 내용은 [API Integration Guide](./API-Integration-Guide)를 참조하세요.