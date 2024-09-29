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
