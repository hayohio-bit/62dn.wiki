# 성능 최적화 가이드

애플리케이션 성능을 향상시키는 방법입니다.

## 📊 백엔드 최적화

### 데이터베이스 쿼리

**N+1 문제 해결:**
```java
// 필수: @EntityGraph 또는 fetch join 사용
@EntityGraph(attributePaths = {"pets"})
List<Shelter> findAllWithPets();

// 또는
@Query("SELECT s FROM Shelter s JOIN FETCH s.pets")
List<Shelter> findAllWithPetsJoin();
```

### 인덱스 추가
```sql
CREATE INDEX idx_user_email ON users(email);
CREATE INDEX idx_pet_status ON pets(status);
CREATE INDEX idx_adoption_user_pet ON adoptions(user_id, pet_id);
```

### 페이지네이션
```java
@GetMapping("/api/pets")
public Page<Pet> getPets(Pageable pageable) {
 return petRepository.findAll(pageable);
}
```

## ⚛️ 프론트엔드 최적화

### 코드 스플리팅
```typescript
// React.lazy를 사용한 lazy loading
const UserProfile = lazy(() => import('./pages/UserProfile'));

function App() {
 return (
 <Suspense fallback={<Loading />}>
 <UserProfile />
 </Suspense>
 );
}
```

### 이미지 최적화
```typescript
// 저품질 트레이스홀더 -> 고품질 이미지
<img 
 src="thumbnail.jpg" 
 data-src="full.jpg" 
 loading="lazy"
/>
```

### 번들 크기 최소화
```bash
# Vite 빌드 분석
npm run build
npx vite-bundle-visualizer
```

## 🚀 캠싱 전략

### Spring Cache
```java
@Cacheable("pets")
public List<Pet> getAllPets() {
 return petRepository.findAll();
}

@CacheEvict(value = "pets", allEntries = true)
public void updatePet(Pet pet) {
 petRepository.save(pet);
}
```

### React Query
```typescript
const { data, isLoading } = useQuery(
 ['pets'],
 fetchPets,
 { staleTime: 5 * 60 * 1000 } // 5분 캠싱
);
```

## 📍 모니터링

### 성능 목표
- API 응답 시간: < 200ms
- 페이지 로딩: < 3s
- Lighthouse Score: > 90

관련: [[FAQ]](FAQ)