## REST API
* REST 원리 기반으로 구현한 API
>
* 클라이언트가 URI로 자원 명시해서 요청하면 서버가 JSON 형식으로 데이터 응답
* HTTP 메서드 사용하여 다양한 작업 수행 => 자원 처리 (정보 가공 방식이 CRUD)
* URI로 리소스 표현 시, 자원에 대한 행위는 HTTP 메서드로 표현 => URI는 리소스만 식별하면 됨(행위 포함 X) 
> 포스트맨에서 'http://localhost:8080/api/library/book' GET 요청 보내면 URL에 맞는 메서드 호출 (@GetMapping("/book")

***

## Entity/DTO 
* Entity => DB에 저장되는 데이터 객체 (DB와 직접적으로 연결)
* DTO => 클라이언트와 서버 간 데이터 전송을 담당
* 왜 둘 다 써야 하는 건지 (DTO 만들 건데 왜 굳이 Entity 만들어서 DTO로 변환해야 됨?)
* => 엔티티 직접 반환하면 엔티티에 존재하는 모든 데이터 반환됨 => 불필요한 데이터 전달, 정보 노출
* Controller에서 DTO 형태로 데이터를 받아 Service에 전달 -> Service에서 DTO를 Entity로 변환, Repository에 Entity 전달 -> Repository는 Entity 전달받아 영속화 처리
> 서비스에서 DTO를 Entity로 변환하는 이유가 JpaRepository는 @Entity 객체를 매핑해서 영속성화를 처리하여 JpaRepository<Entity, ID> Entity를 타입으로 받는다는데 뭔 말이지
Entity가 데이터베이스 영속성의 목적으로 사용되는 객체라는데??
영속성: 데이터 생성한 프로그램 종료되더라도 사라지지 않는 데이터의 특성

***

## builder
* 객체 생성 과정과 표현 방법을 분리하여 다양한 구성의 인스턴스 만드는 생성 패턴 => 생성자 오버로딩 안 해도 됨
* @Builder 어노테이션을 생성자에 사용 => 객체 생성 시, 필드를 매개변수 순서와 관계 없이 원하는 것만 설정 가능 => 매개변수 생성자만 만들면 됨??



@NoArgsConstructor(access = AccessLevel.PROTECTED) => 매개변수 입력받지 않는 기본 생성자 자동으로 생성 (기본 생성자 외부에서 호출 못하도록 PROTECTED)
@AllArgsConstructor => 모든 매개변수 입력받는 생성자 하나를 자동으로 생성 (private)



> 어노테이션 왜 사용해야 하냐면 @Entity랑 @Builder 동시에 사용하기 때문에
@Entity => 매개변수 없는 기본 생성자 필요
@Builder => 매개변수 있는 생성자를 사용
근데 어노테이션 두 개를 동시에 사용하면 생성자 충돌할 수 있음
=> 생성자 어노테이션 사용해서 entity, builder 생성자 직접 지정!

***

## CRUD
* 서버 측에서 요청을 처리하는 방법을 정의
* HTTP 메서드로 요청을 보내면 서버에서 호출되는 메서드가 CRUD 작업을 수행
> Create) POST 메서드는 데이터 생성 요청을 처리하며, 이 요청을 통해 Create 작업을 수행함
<- 이 과정에서 데이터베이스에 새로운 데이터를 추가하는 작업이 이루어짐


> 클라이언트는 새로운 데이터를 생성하기 위해 HTTP 'POST' 요청을 보냄 -> 서버는 'POST' 요청을 받아 해당 데이터를 데이터베이스에 저장함 (서버는 요청 본문에서 데이터를 추출하고, 비즈니스 로직을 처리하여 데이터베이스에 새로운 레코드를 추가함) -> 서버는 작업 결과를 클라이언트에 응답으로 반환함

***

## 의존성 주입

## Annotation
