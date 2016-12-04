Welcome to the helloSpringMVC2 wiki!
# 구성

## [Model](https://github.com/Delfie/helloSpringMVC2/wiki/Model)
* Course.java<br>
강좌에 대한 정보가 담긴 클래스

### Service
* CourseService.java<br>
Controller에서 부터 DAO를 접근하기 위한 클래스

### DAO
* CourseDAO.java<br>
데이터베이스를 접근하기 위한 클래스
* CourseMapper.java<br>
Course객체의 맴버와 레코드의 필드의 매핑에 필요한 클래스

## View
* home.jsp<br>
처음 리퀘스트를 받는 view. 4개의 메뉴가 있고, 각 선택에 따라 다른 페이지로 이동하게 된다.
* creditBySemester.jsp<br>
'학기별 이수 학점 조회'페이지. DB에서 수강 강좌 정보를 읽고 학기별로 정렬하여 보여준다.
* courseListBySemester.jsp<br>
'학기별 이수 학점 조회'페이지에서 선택한 학기에 따른 학점 정보를 보여준다.
* creditByDivision.jsp<br>
'이수 구분별 학점 조회'페이지. 이수 구분에 따라 학점 정보와 그 합을 보여준다.
* courseRegister.jsp<br>
'수강신청'페이지. 수강 신청할 목록에서 과목코드를 입력하면 수강신청이 가능하다.
* registerSuccess.jsp<br>
'수강 신청 성공' 페이지 수강 신청 성공 시, 해당 페이지가 보여지며 더 신청, 신청 현황, 홈으로의 세개의 메뉴가 선택 가능하다.
* registerFail.jsp<br>
'수강 신청 실패' 페이지 수강 신청 실패 시, 해당 페이지가 보여지며 재 신청, 신청 현황, 홈으로의 세개의 메뉴가 선택 가능하다.
* registrationDetails.jsp<br>
'수강 신청 현황' 페이지 현재까지 신청한 강좌를 정렬하여 보여준다.

## Controll
* HomeController.java
