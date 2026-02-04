# 프론트엔드 아키텍처

React + TypeScript 기반 프론트엔드 구조입니다.

## 📁 폴더 구조

```
frontend/
├── src/
│ ├── components/     # 재사용 가능 컴포넌트
│ ├── pages/          # 페이지 컴포넌트
│ ├── hooks/          # Custom Hooks
│ ├── services/       # API 통신
│ ├── store/          # 상태 관리
│ ├── types/          # TypeScript 타입
│ ├── utils/          # 유틸리티 함수
│ └── styles/         # CSS/Tailwind
└── public/          # 정적 파일
```

## 🧩 컴포넌트 패턴

### 페이지 컴포넌트
```typescript
// pages/UserProfile.tsx
import { useParams } from 'react-router-dom';
import { useUser } from '@/hooks/useUser';

export function UserProfile() {
 const { id } = useParams();
 const { user, loading } = useUser(id);
 
 if (loading) return <Loading />;
 
 return <div>{user.name}</div>;
}
```

### 재사용 컴포넌트
```typescript
// components/Button.tsx
interface ButtonProps {
 variant: 'primary' | 'secondary';
 onClick: () => void;
 children: React.ReactNode;
}

export function Button({ variant, onClick, children }: ButtonProps) {
 return (
 <button className={`btn btn-${variant}`} onClick={onClick}>
 {children}
 </button>
 );
}
```

## 💉 상태 관리

- Context API for global state
- React Query for server state

## 🛣️ 라우팅

```typescript
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function App() {
 return (
 <Routes>
 <Route path="/" element={<Home />} />
 <Route path="/users/:id" element={<UserProfile />} />
 </Routes>
 );
}
```

관련: [[API 통합 가이드]](API-Integration-Guide)