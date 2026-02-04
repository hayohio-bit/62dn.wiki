# 보안 가이드

애플리케이션 보안 베스트 프랙티스입니다.

## 🔒 JWT 인증

### 토큰 구조
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### 토큰 발급
```java
public String generateToken(User user) {
 return Jwts.builder()
 .setSubject(user.getEmail())
 .setIssuedAt(new Date())
 .setExpiration(new Date(System.currentTimeMillis() + 86400000))
 .signWith(SignatureAlgorithm.HS512, SECRET_KEY)
 .compact();
}
```

## 🛡️ 보안 체크리스트

### 필수 보안 조치

- ✅ 비밀번호 BCrypt 암호화
- ✅ SQL Injection 방지 (PreparedStatement 사용)
- ✅ XSS 방지 (입력값 검증/살균)
- ✅ CSRF 보호 (Spring Security)
- ✅ CORS 설정
- ✅ HTTPS 사용 (프로덕션)

### 비밀번호 암호화
```java
@Bean
public PasswordEncoder passwordEncoder() {
 return new BCryptPasswordEncoder();
}

public void createUser(UserDto dto) {
 String encodedPassword = passwordEncoder.encode(dto.getPassword());
 User user = new User(dto.getEmail(), encodedPassword);
 userRepository.save(user);
}
```

## 🐛 SQL Injection 방지

**❌ 피할 패턴:**
```java
String query = "SELECT * FROM users WHERE email = '" + email + "'";
```

**✅ 안전한 방법:**
```java
@Query("SELECT u FROM User u WHERE u.email = :email")
Optional<User> findByEmail(@Param("email") String email);
```

## 🛠️ 보안 헤더

```java
@Configuration
public class SecurityConfig {
 @Bean
 public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
 http
 .csrf().disable()
 .cors().and()
 .headers()
 .contentSecurityPolicy("default-src 'self'")
 .and()
 .frameOptions().deny();
 return http.build();
 }
}
```

## 🔑 환경변수 관리

**❌ 하드코딩:**
```java
String apiKey = "sk-1234567890abcdef"; // NO!
```

**✅ 환경변수:**
```java
@Value("${api.key}")
private String apiKey;
```

관련: [[성능 최적화]](Performance-Guide)