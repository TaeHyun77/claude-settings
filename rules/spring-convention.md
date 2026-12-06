# Spring 코딩 컨벤션

### 패키지 및 네이밍
---
- 패키지는 도메인별로 나눈 뒤 그 안에서 계층으로 나눈다. (예: `user/controller`, `user/service`)
- 클래스명 접미사: `XxxController`, `XxxService`, `XxxRepository`, `XxxReqDto`, `XxxResDto`
- DTO 변환은 엔티티 → DTO는 `XxxResDto.from(entity)`, DTO → 엔티티는 `reqDto.toEntity()`로 한다.

### 엔티티
---
- JPA Entity는 Controller 밖으로 직접 노출 금지
- @Setter는 지양하고 의미 있는 비즈니스 메서드로 상태를 변경한다. (예: user.changeNickname(name))
- 공통 속성(`createdAt`, `updatedAt`)은 `BaseEntity`(`@MappedSuperclass`)에 두고 상속한다.
- 연관 관계는 기본적으로 LAZY를 사용한다.
- Cascade와 orphanRemoval은 기본적으로 사용하지 않는다. 부모가 자식의 생명주기를 소유할 때만 명시한다.
- Builder에는 객체 생성에 필요한 값만 포함하고, 식별자와 내부 관리 필드는 제외한다.

### DTO
---
- 요청과 응답은 `XxxReqDto`와 `XxxResDto`로 구성하고, 엔티티를 외부에 직접 노출하지 않는다.
- `XxxReqDto`는 `@Getter`와 `@NoArgsConstructor`를 사용하고, `@Setter`는 사용하지 않는다.
- `XxxResDto`는 `final` 필드와 생성자로 불변하게 작성한다.
- 입력 검증은 `XxxReqDto` 필드에 Bean Validation 어노테이션을 붙이고, Controller 파라미터에 `@Valid`를 사용한다.

### 의존성 주입
---
- 생성자 주입을 기본으로 사용하며 필드 주입과 setter 주입은 지양한다.

### 어노테이션 순서
---
클래스, 인터페이스 등의 어노테이션은 위에서 아래로 다음 순서를 따른다.

1. 나머지 어노테이션 (순서 무관)
2. 생성자 관련: `@NoArgsConstructor`, `@RequiredArgsConstructor`, `@AllArgsConstructor`
3. DB 관련: `@Table`, `@Transactional`
4. 역할: `@RestController`, `@Component`, `@Service`, `@Repository`, `@Configuration`, `@MappedSuperclass`, `@Entity`

### Lombok
---
- `@Data`와 `@EqualsAndHashCode`는 사용하지 않는다.
- 엔티티에 `@ToString`을 사용한다면 연관 필드는 `exclude`로 제외한다.

### Null 처리
---
- `Optional`은 반환값에만 사용하고, 파라미터와 필드에는 사용하지 않는다.

### 설정값
---
- 설정값은  `@Value` 또는 `@ConfigurationProperties`로 주입하고, 코드에 하드코딩하지 않는다.

### 상수와 enum
---
- 매직 넘버와 문자열 상태값은 상수 또는 enum으로 정의한다.