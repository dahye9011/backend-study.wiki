## Bean
* 스프링 컨테이너가 관리하는 자바 객체 => 스프링에 의해 생성, 라이프 사이클 수행, 의존성 주입! (개발자가 아니라 스프링이 제어하는 객체!!)
* 왜 사용하냐면 의존 관계 관리하기 위해서 (<- 객체가 의존 관계 등록할 때 스프링 컨테이너에서 해당하는 빈을 찾고, 그 빈과 의존성 만듦)
* 스프링 컨테이너에 등록 방법 => xml에 직접 등록/@Bean, @Configuration 어노테이션 사용/@Component(@Controller, @Service, @Repository <- 내부에 @Component 가지고 있음) 어노테이션 사용 (스프링이 애플리케이션 시작할 때 이런 어노테이션 붙은 클래스 찾아서 스프링 컨테이너에 빈으로 등록)


## 의존성 주입 (Dependency Injection)
* New 키워드로 객체 직접 생성X, 외부에서 생성해서 사용하려는 객체에 주입 (=> 의존성 ↓)
* 스프링이 @Configuration 클래스에서 @Bean 만나면 객체 생성!
* 세터 주입 => Setter 메소드에 @Autowired
       
      @RestController
      public class LibraryController {
          private LibraryService libraryService;
    
    
          @Autowired
          public void setLibraryController(LibraryService libraryService) {
              this.libraryService = libraryService;
          }

* 필드 주입 => 필드에 @Autowired 붙여주면 자동으로 의존성 주입

       @RestController
       public class LibraryController {
           @Autowired
           private final LibraryService libraryService;
       }

* 생성자 주입 => 생성자 주입받을 객체가 빈으로 등록되어 있다면 @Autowired 생략 O
> Controller
<img width="763" alt="controller" src="https://github.com/user-attachments/assets/0184d3b0-490a-4929-b779-c89662d50ad2">

> Service
<img width="763" alt="Service" src="https://github.com/user-attachments/assets/3601e21c-ebf2-43fb-94ee-7aa056a43667">

* @RestController => 스프링이 LibraryController를 컨트롤러로 인식
* @Service => 스프링이 LibraryService 클래스를 서비스 계층의 빈으로 자동 등록
* 컨트롤러에서 private final LibraryService libraryService; => 사용할 객체를 추가 (생성자 주석 처리한 이유는 @RequiredArgsConstructor가 final 필드 생성자 자동 생성해서 주입)
* @Bean 안 썼는데 왜 제대로 동작하지? => 스프링 컴포넌트 스캔으로 @Service 자동으로 빈 등록!!
* => 스프링이 LibraryService를 빈으로 만들고 LibraryController에 의존성 주입!! 

> 컴포넌트 스캔 => @Component 가진 모든 대상 가져와서 빈에 등록하기 위해 찾음 (@Controller, @Service, @Repository는 @Component 상속받음!)

> 생성자 주입 방법이 권장되는 이유 => 순환 참조 방지(필드, 세터 주입은 빈 객체를 먼저 생성하고 의존성을 주입해서 빈 객체 생성 시점에는 순환 참조 발생하는지 알 수 없음 근데 생성자 주입은 주입 -> 생성이라 컴파일 시점에 감지 가능), final로 선언해서 수정 X(객체 생성 시점에 빈 객체 초기화해서 null 값 아님 보장 + 초기화된 객체 변경 X), 테스트 코드 작성 쉬움 

## ORM (Object Relational Mapping)
* 객체의 필드와 데이터베이스의 데이터 매핑
* 내가 코드로 생성한 객체가 DB 테이블이랑 연결
* JPA에서 DB에 접근할 때, 직접 쿼리문 만들지 않고 메소드를 통해 관리
* => 객체를 통해 간접적으로 데이터베이스 데이터 다루기 가능 (직관적인 코드로 데이터 조작)

> ORM 사용하면 DB 종속성이 줄어든다는 게 장점이라는데 이게 왜 좋은 거지?

## JPA (Java Persistence API)
* 자바의 ORM 기술을 쉽게 구현하도록 도와주는 API
* JPA는 애플리케이션과 JDBC 사이에서 동작
* JDBC (Java Database Conectivity) => DB 상호작용 할 수 있도록 하는 자바 API
* JPA 사용하면, JPA 내부에서 JDBC 사용하여 SQL 생성하고 DB 통신 (=> 개발자가 직접 JDBC API 쓸 필요 X)

> JPA는 영속성 컨텍스트 구현체인 EntityManager를 통해 DB와의 통신을 효율적으로 관리(EntityManager가 엔티티 생명 주기를 관리하고, DB와의 연결 정보를 저장), 사용자가 엔티티에 대한 CRUD 실행했을 때 엔티티와 관련된 테이블에 대한 적절한 SQL 쿼리문 생성(JPA가 연결 정보를 바탕으로 자동으로 생성해 줌), 쿼리문은 EntityManager가 관리하다가 필요 시 JDBC API를 통해 DB에 날림

## Hibernate
* JPA 구현체 (JPA는 인터페이스 모음, 자바에서 인터페이스랑 해당 인터페이스 구현한 클래스와 같은 관계)

> Spring Data JPA => 하이버네이트 기능을 개발자가 더욱 편하게 사용하도록 모듈화, repository 개발 시 인터페이스만 작성하면 실행 시점에 스프링 데이터 JPA가 구현 객체 생성하여 DI 시켜줌 !!


> HIbernate랑 Spring Data JPA 둘 다 JPA 구현체인 것 같은데 뭐가 다름?

## Spring Data JPA 
* JPA 기반 애플리케이션 개발을 간편하게 해 주는 라이브러리/프레임워크
* 하이버네이트 기능을 개발자가 더욱 편하게 사용하도록 모듈화
* Repository 인터페이스 제공 => JPA 기반 애플리케이션 개발 편하게
* repository 개발 시 인터페이스만 작성하면 실행 시점에 스프링 데이터 JPA가 구현 객체 생성하여 DI 시켜줌 !!

## JPARepository
* Spring Data JPA에서 제공하는 인터페이스, JPA 사용하여 DB 조작하기 위한 메서드 제공
* JPARepository 인터페이스 상속받는 인터페이스를 정의하면, 해당 인터페이스 구현하는 클래스는 JPA에서 제공하는 메서드를 사용 가능 !!
* DB 추가, 조회, 수정, 삭제의 findAll(), findById(), save() 등의 메서드 사용 가능 => 쉽고 간편하게 CRUD 조작 !! (JDBC 코드 작성하지 않고도 DB와의 데이터 접근 작업 처리)

## Transaction
* 한꺼번에 수행되어야 할 과정을 묶음 (작업 단위!!)
* DB와 애플리케이션 간의 데이터 교환에 안전성 확보
* 트랜잭션 작업 부분 완료 => 트랜잭션 마지막까지 실행되었지만, Commit 연산 실행 X
* 완료 => Commit 연산 실행한 후의 상태 (Commit 될 때까지 DB에 작업 내용 반영 X)
* 트랜잭션 작업 실패 => 트랜잭션 실행에 오류 발생하여 중단된 상태
* 철회 => 트랜잭션이 비정상적으로 종료되어 Rollback 연산 수행한 상태
* Commit => 해당 처리 과정을 DB에 영구 저장, 이전 데이터 완전히 반영되어 update
* Roll-back => 트랜잭션 처리 과정에서 발생한 변경 사항 취소, 시작되기 이전 상태로 돌아감 (마지막 Commit 완료한 시점으로), 롤백 적용되지 않는 명령어도 있음
> @Transactional => 해당 범위 내 메서드가 트랜잭션 되도록 보장, 적용된 범위에서 프록시 객체 생성되어 자동으로 커밋/롤백 진행 (메서드에 대한 프록시 만들어서 앞뒤에 트랜잭션 시작과 끝을 추가해둠)

## 영속성 컨텍스트
* 엔티티 매니저가 엔티티 저장하고 관리하는 저장소
* 엔티티를 식별자 값(@Id로 기본 키와 매핑된 값)으로 구분
* 영속 상태가 되기 위해 반드시 식별자 존재해야 함
* 1차 캐시에 엔티티 저장 (1차 캐시에 없으면 DB 조회해서 엔티티 생성하고 1차 캐시에 저장 후, 영속 상태 엔티티 반환)
* 변경 감지(dirty checking) => 1차 캐시에 들어 있는 엔티티 변경 시, 변경 내용 감지해서 트랜잭션 커밋 시점에 DB에 반영
* 지연 로딩(lazy loading) => 연관 관계 매핑 되어 있는 엔티티 조회 시, 조회 시점에는 연관된 엔티티를 실제 객체 대신 프록시 객체로 로딩

## validation
* 데이터 값이 유효한지, 잘못된 내용이 있는지 확인 (형식이 잘못 되었다거나)
* Java Bean Validation
> JavaBean 내에 어노테이션으로 검증 방법 명시! (주로 요청 바디나 요청 파라미터 검증, @NotNull => null 불가, @Size => 문자 길이 측정 등), 어노테이션으로 명시해두고 RequestBody에 @Valid 달아두면 유효성 검증 통과되었을 때만 메서드로!! (@Valid는 ArgumentResolver에 의해 처리됨, 오류 생기면 MethodArgumentNotValidException 예외 발생하고 400 에러)

* Validator 
> Validator 인터페이스 구현하는 클래스 생성해서 스프링 빈으로 등록! => 조금 더 복잡한 로직으로 유효성 검증 가능 근데 클래스 따로 정의해서 테스트, 유지보수 어려움 (=> @Component로 Validator 클래스 빈으로 등록해서 서비스나 컨트롤러에서 사용 가능)

## ERD (Entity Relationship Diagram)
* DB 구조를 나타낸 다이어그램 (DB의 테이블을 엔티티로 표현)
* 모든 엔티티는 하나 이상의 식별자 가져야 함
* 카디널리티로 두 엔티티 사이의 대응 관계 표시
* [ERD 설계](https://www.erdcloud.com/d/BtJ3uAQesx9xDmHQg)


> UML이랑 뭐가 다름? => ERD는 엔티티 간의 관계 정의하고 엔티티의 속성을 나타냄, UML은 객체 지향 설계를 기반으로 클래스 간의 관계를 나타냄!
