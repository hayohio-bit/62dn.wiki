# 테스트 가이드

단위 테스트와 통합 테스트 작성 가이드입니다.

## 🧪 단위 테스트 (JUnit 5)

### Service 테스트
```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
 @Mock
 private UserRepository userRepository;
 
 @InjectMocks
 private UserService userService;
 
 @Test
 @DisplayName("사용자 조회 성공")
 void getUserSuccess() {
 // Given
 Long userId = 1L;
 User user = new User(userId, "test@example.com", "Test User");
 when(userRepository.findById(userId)).thenReturn(Optional.of(user));
 
 // When
 User result = userService.getUser(userId);
 
 // Then
 assertThat(result).isNotNull();
 assertThat(result.getId()).isEqualTo(userId);
 }
 
 @Test
 @DisplayName("사용자 조회 실패 - Not Found")
 void getUserNotFound() {
 // Given
 Long userId = 999L;
 when(userRepository.findById(userId)).thenReturn(Optional.empty());
 
 // When & Then
 assertThrows(NotFoundException.class, () -> {
 userService.getUser(userId);
 });
 }
}
```

## 🌐 통합 테스트

### Controller 테스트
```java
@SpringBootTest
@AutoConfigureMockMvc
class UserControllerTest {
 @Autowired
 private MockMvc mockMvc;
 
 @Test
 void getUserApi() throws Exception {
 mockMvc.perform(get("/api/users/1"))
 .andExpect(status().isOk())
 .andExpect(jsonPath("$.id").value(1))
 .andExpect(jsonPath("$.email").exists());
 }
}
```

## ⚛️ React 테스트 (Jest + RTL)

```typescript
import { render, screen } from '@testing-library/react';
import { UserProfile } from './UserProfile';

describe('UserProfile', () => {
 it('사용자 이름을 표시한다', () => {
 render(<UserProfile name="홍길동" />);
 expect(screen.getByText('홍길동')).toBeInTheDocument();
 });
});
```

## 🎯 테스트 커버리지 목표

- 단위 테스트: 70% 이상
- 통합 테스트: 주요 API 필수

## 🛠️ 테스트 실행

```bash
# 백엔드
cd backend
./gradlew test

# 프론트엔드
cd frontend
npm test
```

관련: [[보안 가이드]](Security-Guide)