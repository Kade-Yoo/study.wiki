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
\t\tString morningMealMenuQuery = "SELECT mainDish, sideDish FROM tbl_food_menu WHERE mealType = '1' "; 
		
\tResultSet rs = stmt.executeQuery(morningMealMenuQuery);
}
	
	public Food 점심() {
		String lunchMealMenuQuery = "SELECT mainDish, sideDish FROM tbl_food WHERE mealType = '2' ";  
		
		ResultSet rs = stmt.executeQuery(lunchMealMenuQuery);
	}
<pre><code>
- 테이블 간 - 데이터 간 깊이 연관되어 있어 중심이 되는곳에 하나의 변경이 발생해도 여러 곳에 변경이 발생
- 개발자는 Business Logic 뿐만 아니라 SQL Query까지 신경써야 했습니다.

 ##### 반복으로 인한 효율성 저하

식사 메뉴 테이블 tbl_food_menu 가 있습니다. 이 테이블을 이용해 아침, 점심을 조회합니다.
<pre><code>
        public Food 아침() {
		String morningMealMenuQuery = "SELECT mainDish, sideDish FROM tbl_food_menu WHERE mealType = '1' "; 
		
		ResultSet rs = stmt.executeQuery(morningMealMenuQuery);
	}
	
	public Food 점심() {
		String lunchMealMenuQuery = "SELECT mainDish, sideDish FROM tbl_food WHERE mealType = '2' ";  
		
		ResultSet rs = stmt.executeQuery(lunchMealMenuQuery);
	}
</code></pre>
이 때 우리는 Query와 실행을 중복으로 작성하게 될 것입니다. 


 ##### 관계의 복잡성
=> 예제

 ##### 객체지향의 특성
- 상속(Inheritance)
- 다형성(Polymorphism)
- 캡슐화(Encapsulation)
- 추상화(Abstraction)

##### 객체지향과 관계테이블 간 변환

- 상속 => 부모객체 데이터를 자식객체에서 선언한 후 조회
- 연관관계 => 연관객체를 내부에 선언한 후 조회
- 객체 그래프 탐색 => 연관객체를 내부에 선언한 후 전체 조회 (즉시로딩, 지연로딩)
                  => 즉시로딩 - 전체 조회할 때 데이터 가져옴
                  => 지연로딩 - 데이터를 사용할 시점에 조회
- 비교 => 동일성 비교(==)와 동등성 비교(equal) 구분 안함

// 한번 써놓고 전체 구성을 바꾸자....