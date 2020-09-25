## Servlet과 JSP를 이용한 웹 애플리케이션
### - 회원가입과 로그인 기능 구현

### **controller**
* **DoLogin.java**    
loginForm에 입력된 id와 password를 getParameter로 받아 CustomerService의 login 메소드의 리턴값과 비교하여 로그인 성공/실패 결정
* **DoRegister.java**  
registerForm에 입력된 id,password,name,gender,email을 getParameter로 받아 CustomerService의 register 메소드를 호출한다. 호출된 register 메소드에서 addCustomer을 호출하여 customers에 회원정보를 추가한다.
* **Home.java**

### **model**
Customer.java

### **service**
CustomerService.java

### **view**
error.jsp
loginFail.jsp
loginForm.jsp
loginSuccess.jsp
registerForm.jsp
registerSuccess.jsp

### **WEB-INF**
index.jsp