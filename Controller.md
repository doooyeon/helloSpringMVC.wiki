## HomeController
*  Home으로 부터 오는 request를 처리하는 controller
*  @RequestMapping("/")
*  home.jsp를 보여줌

## CourseController
*  학사관리에 대해 클라이언트 request를 처리하는 controller
*  클라이언트의 request를 RequestMapping
*  CourseService를 통해 BusinessLogic 수행
*  Model에 결과값을 저장
*  Viewname을 리턴

***
1. @RequestMapping("/showcreditbysemester")
 *  ㅇㅇㅇ
 *  creditbysemester.jsp를 보여줌

2. @RequestMapping("/showcoursebysemester")
 *  
 *  coursebysemester.jsp를 보여줌

3. @RequestMapping("/showcreditbydivision")
 *  
 *  creditbydivision.jsp를 보여줌

4. @RequestMapping("/registerforcourses")
 *  
 *  registerforcourses.jsp를 보여줌

5. @RequestMapping("/doregister")
 *  
   *  registerforcourses.jsp를 보여줌
 *  
   *  registersuccess.jsp를 보여줌

6. @RequestMapping("/showregisteredcourses")
 *  
 *  registeredcourse.jsp를 보여줌

***

## CourseService
*  Controller에서 부터 DAO를 접근하기 위한 클래스

## CourseDAO
*  데이터베이스를 접근하기 위한 클래스
*  JdbcTemplate를 이용해 sql문의 결과를 얻어옴

## CourseMapper
*  sql문 결과의 레코드를 Course객체로 매핑하는 클래스