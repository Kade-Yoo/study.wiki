JPA 소개
======================

회사에서 JPA란 단어를 처음 접한 후 새로운 기술에 대한 호기심이 생겼습니다.

저는 주로 책을 읽으며 따라하는 공부를 했고, 이런 공부법으로 인해 단기 학습력이 좋았을지언정 장기적으로 효율성이 떨어졌습니다. 
JPA 공부는 공부방식을 변화하여 이해와 설명에 초점을 맞췄고 "남는" 지식을 만들기 위해 시작했습니다. 

 1장 JPA 소개
----------------------------

 #### 기존 SQL 사용 방식의 문제점

- 내부 복잡성 증가
<pre><code>
public Food 아침() {
	String morningMealMenuQuery = "SELECT mainDish, sideDish FROM tbl_food_menu WHERE mealType = '1' "; 
		
	ResultSet rs = stmt.executeQuery(morningMealMenuQuery);
}
	
public Food 점심() {
	String lunchMealMenuQuery = "SELECT mainDish, sideDish FROM tbl_food WHERE mealType = '2' ";  
		
	ResultSet rs = stmt.executeQuery(lunchMealMenuQuery);
}
</pre></code>

- 연관관계
<pre><code>
엑셀 표로 Table 변화 표현

변화로 인한 코드 변화 
</pre></code>

이러한 문제점들로 인해 개발자는 Business Logic 뿐만 아니라 SQL Query까지 신경써야 했습니다.

 #### 객체중심개발 - 기존 SQL 사용 문제에 대한 해결책
- 공통 코드 분리
- 독립성을 보장한 연관관계

 ##### 객체지향의 특성
- 상속(Inheritance) : 확장
- 다형성(Polymorphism) : 동일한 이름의 메소드를 환경에 맞게 사용
- 캡슐화(Encapsulation) : 외부에서 접근을 제한
- 추상화(Abstraction) : Application 관점에서 재구성하여 사용

 #### 관계 테이블과 객체 
- 상속 => 부모객체 데이터를 자식객체에서 선언한 후 조회
- 연관관계 => 연관객체를 내부에 선언한 후 조회
- 객체 그래프 탐색 => 연관객체를 내부에 선언한 후 전체 조회 (즉시로딩, 지연로딩)
                  => 즉시로딩 - 전체 조회할 때 데이터 가져옴
                  => 지연로딩 - 데이터를 사용할 시점에 조회
- 비교 => 동일성 비교(==)와 동등성 비교(equal) 구분 안함

 #### ORM (Object Relation Mapping)
- 관계 데이터베이스와 객체를 맵핑해주는 프레임워크
- 주로 사용되는 ORM은 Hibernate

 #### JPA란
- Hibernate 기반 Java 표준 ORM API 명세
- Java Application 과 JDBC Api 사이에서 관계 데이터베이스를 객체로 맵핑해주는 역할

 #### JPA 특징
-
-
