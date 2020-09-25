## Servlet과 JSP를 이용한 웹 애플리케이션(MVC Architecture)
### - 회원가입과 로그인 기능 구현

##  Model(Java Beans)
### **model**
* **Customer.java**
id,password,name,gender,email의 기본생성자와 getter,setter이 작성되어 있다. lombok을 통해 반복되는 코드를 줄였다.


## View(JSP)
### **view**
* **error.jsp** 오류 발생 시 나타나는 페이지이다.
* **loginFail.jsp** 로그인 실패 시 나타나는 페이지이다.
* **loginForm.jsp** id와 password를 입력하여 로그인을 시도하는 페이지이다.
* **loginSuccess.jsp** 로그인 성공 시 나타나는 페이지이다.
* **registerForm.jsp** id,password,name,gender,email을 입력하여 회원가입을 시도하는 페이지이다.
* **registerSuccess.jsp** 회원가입 성공 시 나타나는 페이지이다. 


##  Controller(Servlet)
### **controller**
* **DoLogin.java**    
loginForm에 loginForm.jsp에 입력된 id와 password를 getParameter로 받아 CustomerService의 login 메소드의 리턴값과 비교하여 로그인 성공/실패 결정
* **DoRegister.java**  
registerForm에 입력된 id,password,name,gender,email을 getParameter로 받아 CustomerService의 register 메소드를 호출한다. 호출된 register 메소드에서 addCustomer을 호출하여 customers에 회원정보를 추가한다.
* **Home.java**
사용자의 action값에 따라 loginForm.jsp/registerForm.jsp/error.jsp를 호출한다.


### **service**
* **CustomerService.java**
싱글톤 패턴을 사용해 하나의 인스턴스만 생성해 DoLogin과 DoRegister이 객체를 동시에 사용할 수 있도록 한다.
addCustomer 메소드와 customers 해시맵을 통해 회원정보를 저장한다.



