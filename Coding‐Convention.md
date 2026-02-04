# 코딩 컨벤션

팀의 코드 스타일 가이드입니다.

## ☕ Java 컨벤션

### 네이밍

- **클래스**: PascalCase (`UserService`)
- **메소드/변수**: camelCase (`getUserById`)
- **상수**: UPPER_SNAKE_CASE (`MAX_SIZE`)
- **패키지**: lowercase (`com.petmatch.service`)

### 클래스 구조
```java
public class UserService {
 // 1. 상수
 private static final int MAX_RETRY = 3;
 
 // 2. 필드
 @Autowired
 private UserRepository userRepository;
 
 // 3. 생성자
 public UserService() {}
 
 // 4. 메소드
 public User getUser(Long id) {
 return userRepository.findById(id)
 .orElseThrow(() -> new NotFoundException("User not found"));
 }
}
```

### 코드 스타일

- 인덴트: 4개 공백
- 중괄호: 동일 라인
- 한 줄 길이: 120자 이내

## 🎶 TypeScript 컨벤션

### 네이밍

- **편수**: camelCase (`userName`)
- **함수**: camelCase (`getUserData`)
- **타입/인터페이스**: PascalCase (`UserDto`)
- **상수**: UPPER_SNAKE_CASE (`API_URL`)

### 컴포넌트
```typescript
interface UserProps {
 id: number;
 name: string;
}

export function UserProfile({ id, name }: UserProps) {
 return (
 <div className="user-profile">
 <h1>{name}</h1>
 </div>
 );
}
```

### 타입 정의
```typescript
type UserStatus = 'active' | 'inactive' | 'pending';

interface User {
 id: number;
 email: string;
 status: UserStatus;
}
```

## 📝 주석

### JavaDoc
```java
/**
 * 사용자 정보를 조회합니다.
 * 
 * @param id 사용자 ID
 * @return 사용자 정보
 * @throws NotFoundException 사용자를 찾을 수 없을 때
 */
public User getUser(Long id) {
 // ...
}
```

### JSDoc
```typescript
/**
 * 사용자 데이터를 가져옵니다
 * @param id - 사용자 ID
 * @returns Promise<User>
 */
async function fetchUser(id: number): Promise<User> {
 // ...
}
```

## ⚠️ 피할 패턴

- Magic number 사용
- Deep nesting (3 depth 이상)
- God class/method
- 불필요한 주석

관련: [[테스트 가이드]](Testing-Guide)