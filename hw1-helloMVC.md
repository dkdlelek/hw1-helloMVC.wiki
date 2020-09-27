Homework1 보고서 - 웹프레임워크N반
모바일 소프트웨어트랙 1871401 이예찬

Eclipse에서 dynamic web project로 hw1-helloMVC라는 이름으로 프로젝트 설정해주었고 
중요 구성은 Java Resources에 controller/model/service 각 패키지에 DoLogin.java,DoRegister.java,Home.java/Customer.java/CustomerService.java와 
WebContexnt 밑에 view 폴더에error.jsp/loginFail.jsp/loginForm.jsp/loginSuccess.jsp/registerForm.jsp/registerSuccess.jsp로 이루어져 있습니다.

프로젝트를 실행을 시키게 되면 index.jsp에 구성된 코드로 login page 와 register page 하이퍼링크를 선택할 수 있는 페이지가 나옵니다.
먼저 회원정보 등록을 하기위해 register page로 이동하면 view/registerForm.jsp에 구성된 코드로 고객정보 등록 페이지가 나옵니다. 해당 페이지에서 정보를 입력후 버튼을 눌러 submit을 할 경우 customer값이 null인 경우 error.jsp로 이동하고 그 외에는 registerSuccess.jsp로 이동하도록 DoRegister.java에서 코드를 구성하였습니다.
register page에서 저장된 회원정보는 customerService.java에서 Map에 저장되고 싱글톤으로 코드가 구성되어 있기 때문에 외부에서 접근할 수 있도로 getInstance()를 사용하여 instance를 리턴합니다.
다시 home page로 돌아와서 login page로 이동하여 등록된 정보를 입력후 submit을 할 경우 customer값이 null인 경우 loginFail.jsp로 이동하고 그 외에는 loginSucces.jsp로 이동하도록 DoLogin.java에서 구성하였습니다.