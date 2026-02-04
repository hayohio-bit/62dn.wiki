# 백엔드 아키텍처

Spring Boot 기반 백엔드 아키텍처를 설명합니다.

## 🏛️ 레이어 구조

```
Controller (API 엔드포인트)
     ↓
Service (비즈니스 로직)
     ↓
Repository (데이터 접근)
     ↓
Entity (도메인 모델)
```

## 📁 패키지 구조

```
com.petmatch
├── controller/      # REST API 컴트롤러
├── service/         # 비즈니스 로직
├── repository/      # JPA 리포지토리
├── entity/          # JPA 엔티티
├── dto/             # 데이터 전송 객체
├── config/          # 설정 클래스
├── security/        # 보안 관련
├── exception/       # 예외 처리
└── util/            # 유틸리티
```

## 📊 주요 컴포넌트

### Controller
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
 @Autowired
 private UserService userService;
 
 @GetMapping("/{id}")
 public ResponseEntity<UserDto> getUser(@PathVariable Long id) {
 return ResponseEntity.ok(userService.getUser(id));
 }
}
```

### Service
```java
@Service
@Transactional
public class UserService {
 @Autowired
 private UserRepository userRepository;
 
 public UserDto getUser(Long id) {
 User user = userRepository.findById(id)
 .orElseThrow(() -> new NotFoundException("User not found"));
 return UserMapper.toDto(user);
 }
}
```

### Repository
```java
public interface UserRepository extends JpaRepository<User, Long> {
 Optional<User> findByEmail(String email);
}
```

## 🔒 보안

- Spring Security + JWT 인증
- CORS 설정
- Password BCrypt 암호화

관련 문서:
- [[보안 가이드]](Security-Guide)
- [[API 명세]](API-Specification)