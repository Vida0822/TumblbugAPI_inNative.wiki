# 📌 회원가입 

### ✔️ 계정 생성

* 회원가입 요청 시 매개변수로 넘어온 '이름, 이메일, 비밀번호'을 받아 회원가입에 필요한 정보를 정리해둔 joinRequest 객체 생성

* 중복 가입을 막기 위해 이메일로 DB에서 회원 정보 조회 후 회원가입 허용. 계정 존재 시 다시 회원가입 페이지로 이동하여 "중복된 계정" 메세지 출력. 

* 회원가입 성공시 메인페이지로 이동


  </br></br>

### 💻 code

<details>
<summary>JoinHandler.java</summary>
<div markdown="1">   


```java
private String processSubmit(HttpServletRequest req, HttpServletResponse res) {
		
		JoinRequest joinReq = new JoinRequest();
		
		joinReq.setName(req.getParameter("name"));
		joinReq.setEmail(req.getParameter("email"));
		joinReq.setConfirmEmail(req.getParameter("confirmEmail"));
		joinReq.setPassword(req.getParameter("password"));
		joinReq.setConfirmPassword(req.getParameter("confirmPassword"));
		
		// errors HashMap 생성 -> 에러체크 (유효송 검사 체크_server'v) 
		Map<String, Boolean> errors = new HashMap<>();
		req.setAttribute("errors", errors); 
		// 이 errors 를 request 객체에 넣어줌 -> 포워딩된 joinForm.jsp 에서 얻어올 수 있음 
		
		joinReq.validate(errors); // 입력 잘못됐으면 errors map에 추가 
		
		if (!errors.isEmpty()) {
			return FORM_VIEW;
		} //if 
		
		// 회원가입 처리 - DB 
		try {
			joinService.join(joinReq);
            
			String location = "/tumblbug/listProject.do" ; 
			try {
				res.sendRedirect(location);
			} catch (IOException e) {
				e.printStackTrace();
			}
			return null ; 
			
		} catch (DuplicateIdException e) {
			errors.put("duplicateId", Boolean.TRUE);
			System.out.println("이미 존재하는 계정입니다!");
			return FORM_VIEW;
		}
	} // processSubmit
```

</div>
</details> 

<details>
<summary>JoinService.java</summary>
<div markdown="1">


```java
	public void join(JoinRequest joinReq) {
		Connection conn = null;
		try {
			conn = ConnectionProvider.getConnection();
			conn.setAutoCommit(false);
			
			// 중복체크용 member 객체  
			 Member member = memberDao.selectById(conn, joinReq.getEmail()); 
			 if (member != null) {
				 JdbcUtil.rollback(conn); 
				 throw new  DuplicateIdException(); 
				 }
			 
			
			// 존재하는 id가 아니면 INSET 
			memberDao.insert(conn, 
					new Member(
							joinReq.getEmail(), 
							joinReq.getPassword(), 
							joinReq.getName() 
					));
			conn.commit();
		} catch (SQLException | NamingException e) {
			JdbcUtil.rollback(conn); // service의 주기능 : 잘못되면 전체 롤백 
			throw new RuntimeException(e);
		} finally {
			JdbcUtil.close(conn);
		}
	} // join 
```

</div>
</details> 

<details>
<summary>MemberDAO</summary>
<div markdown="1">


```java
// insert (회원가입, 계정생성) 
public void insert(Connection conn, Member mem) throws SQLException {
	try (PreparedStatement pstmt = 
			conn.prepareStatement("insert into member(M_CD, M_EMAIL, M_password, M_name, M_url, M_privacy, m_message, m_up, m_pro, m_liked, m_follow, m_mk) "
						+ " values('MEM'||SEQ_MEMBER.NEXTVAL,?,?,?, DBMS_RANDOM.STRING('L', 16), '1', '1', '1', '1', '1', '1', '0')")) {
			pstmt.setString(1, mem.getM_email());
			pstmt.setString(2, mem.getM_password());
			pstmt.setString(3, mem.getM_name());
			pstmt.executeUpdate();
		}
	} // insert
```

</div>
</details> 



### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">
<br>
<img width="317" alt="회원가입" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/93fe0c6c-5cf7-4987-aab3-d8b4064a865f">



</div>
</details> 


<hr>


### ✔️ 입력값 유효성 검사 

입력하는 이름, 이메일, 비밀번호가 사이트에서 규정한 형식에 맞는지 비교해 메세지를 출력한다. 

### 💻 code

<details>
<summary>joinForm.jsp</summary>
<div markdown="1"> 


```jsp
<script>
  	var name = document.getElementById("name"); 
  	const namecheck =/^[가-힝]{2,20}$/;;
  	var email = document.getElementById("email");
  	var confirmEmail = document.getElementById("confirmEmail");
	const valid_txt = /^[A-Za-z0-9_\.\-]+@[A-Za-z0-9\-]+\.[A-Za-z0-9\-]+/; 
	var password = document.getElementById("passwd");
    var passwordcheck = document.getElementById("confirmPassword");
    var check =  document.getElementById("check");
    
	$(function() {	    
	    $("#name").on("keyup", function (){
	    	console.log( event.which )
	  
	    		if ($(this).val().length < 2 || $(this).val().length > 20) {
		    		  $("#name2").text("이름은 2자 이상, 20자 이하로 입력하세요.").css('color', 'red');
		    			$("#name2").addClass("bNLAzX");
		    			$("#name2").removeClass("dXKaPI");
		    	  }else {
		    		  $("#name2").text("");
				}// if
				
	    });

    email.onkeyup = function (event) {
    	  event.preventDefault();
    	  if (valid_txt.test(email.value)==false) {
    		  
    		  $("#email2").text("유효하지 않은 이메일 형식입니다.").css('color', 'red');
    		  $("#email2").addClass("bNLAzX");
  			$("#email2").removeClass("dXKaPI");
    		  email.focus();
    		  return false;
    	  }else {
    		  $("#email2").text("");
			};//if
			
    };//email 
   
     	password.onkeyup = function (event) {
    	event.preventDefault();
    	if (password.value.length < 6 || password.value.length > 20) {
	    	$("#pw2").text("비밀번호를 6자리 이상, 20자리 이하로 입력해주세요.").css('color', 'red');
	    	$("#pw2").addClass("bNLAzX");
  			$("#pw2").removeClass("dXKaPI");
	    	  $(this).val( $(this).val().replace(/ /g, '') );
	    	password.focus();
	    	
	    }else {
    		  $("#pw2").text("");
		}; // if password      
</script>  
```



</div>
</details> 

### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">

<br>
<img width="317" alt="회원가입 유효성" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/a6861361-f163-4f99-a317-231a46d3e0c0">

</div>
</details> 

</br></br></br>

<hr>


### ✔️ 이메일/비밀번호 확인 

회원 가입할 때 작성한 이름과 이메일을 DB에서 가져와서 사용자가 입력한 값과 비교를 해서 값이 일치할 때 사용자의 ID를 보여준다.

이메일/비밀번호 입력란에 입력한 값과 확인란에 입력한 값이 같은지 확인해 메세지를 출력한다. 

### 💻 code

<details>
<summary>joinForm.jsp</summary>
<div markdown="1"> 


```jsp
<script> 
confirmEmail.onkeyup = function (event) {
    	event.preventDefault();
    	  if (confirmEmail.value != email.value) {
    		
		        $("#confirmEmail2").text("이메일 주소가 일치하지 않습니다").css('color', 'red');
		        $("#confirmEmail2").addClass("bNLAzX");
	  			$("#confirmEmail2").removeClass("dXKaPI");
		        confirmEmail.focus();
		        $(this).val( $(this).val().replace(/ /g, '') );
		      
		    }else {
    		  $("#confirmEmail2").text("");
			}; // confirmEmail 
		    
		
    }//confirmEmail
    
   passwordcheck.onkeyup = function () {
    		event.preventDefault();
		 if(passwordcheck.value != password.value){
				$("#confirmPassword2").text("패스워드 패스워드 확인이 동일하지 않습니다.").css('color', 'red');
				$("#confirmPassword2").addClass("bNLAzX");
	  			$("#confirmPassword2").removeClass("dXKaPI");
				passwordcheck.focus();
				  $(this).val( $(this).val().replace(/ /g, '') );
			 return false;
    	
    }else {
 		  $("#confirmPassword2").text("");
	};// ifpasswordcheck
	
    };//  passwordcheck.onkeyup
</script>
```

</div>
</details> 

### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">

<br>
<img width="317" alt="아이디확인" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/b0a0b49d-0be3-454d-a471-0e98847d314a">


</div>
</details>

<hr>



### ✔️ 약관동의 체크박스

필수 약관을 다 동의해야 회원가입 요청이 되도록 처리한다. 

* 필수 동의 체크박스가 다 체크되어있지 않으면 "필수 동의 내용을 체크해주세요." 출력
* 최상단 체크박스 클릭 시 하단 하단 체크박스 활성, 비활성화
* 체크박스 '모두 동의' 버튼 구현

### 💻 code

<details>
<summary>joinForm.jsp</summary>
<div markdown="1"> 


```jsp
<script>
	$(".nomal").on("click", function() {
		if( $(".nomal:checked").length != 3 ) {			
		$("#do").text("필수 동의 내용을 체크해주세요.").css('color', 'red');
		}else{
			$("#do").text("");
		}
	});
//최상단 체크박스 클릭 시 하단 체크박스 활성, 비활성화 (동기화안됨)

$(document).ready(function(){
 //최상단 체크박스 클릭
 $("#checkbox1").click(function(){
     //클릭되었으면
     if($("#checkbox1").prop("checked")){
         //input태그의 name이 chk인 태그들을 찾아서 checked옵션을 true로 정의
         $("input[name=checkOne]").prop("checked",true);
         //클릭이 안되있으면
     }else{
         //input태그의 name이 chk인 태그들을 찾아서 checked옵션을 false로 정의
         $("input[name=checkOne]").prop("checked",false);
     }
 })
})

//모두 => 동기화
function allCheckFunc( obj ) {
 $("[name=privacyThirdParty]").prop("checked", $(obj).prop("checked") );
}

//체크박스 체크시 전체선택 체크 여부 
function oneCheckFunc( obj )
{
 var allObj = $("[name=allAgreements]");
 var objName = $(obj).attr("name");

 if( $(obj).prop("checked") )
 {
     checkBoxLength = $("[name="+ objName +"]").length;
     checkedLength = $("[name="+ objName +"]:checked").length;
     
     // console.log("checkBoxLength : " + checkBoxLength + ", checkedLength : " + checkedLength);
     // 확인용

     if( checkBoxLength == checkedLength ) {
         allObj.prop("checked", true);
     } else {
         allObj.prop("checked", false);
     }
 }
 else
 {
     allObj.prop("checked", false);
 }
}

$(function(){
 $("[name=allAgreements]").change(function(){
     allCheckFunc( this );
 });
 
 $("[name=privacyThirdParty]").change(function(){
     oneCheckFunc($(this));
 });
}); 

</script>
```




</div>
</details>

### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">
<br>

<img width="300" alt="회원가입약관" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/9abcac06-b840-4678-b320-e37d64167b27">

</div>
</details> 



<br>
<br>


# 📌 회원탈퇴

* 회원탈퇴 요청 시 세션에 등록된 회원 객체의 '이메일, 비밀번호'을 받아 회원탈퇴에 필요한 정보를 정리해둔 LeaveRequest객체 생성

* 해당 이메일로 조회되는 회원정보 삭제 

* 회원탈퇴 성공시 메인페이지로 이동


### ✔️ 계정 삭제 

### 💻 code

<details>
<summary>LeaveHandler.java</summary>
<div markdown="1">

```java
private String processSubmit(HttpServletRequest req, HttpServletResponse res) throws IOException {
	Member member = (Member)req.getSession().getAttribute("authUser");
	String email = member.getM_email();
	String password = req.getParameter("password");

	LeaveRequest leaveReq = new LeaveRequest(email, password);
		
	Map<String, Boolean> errors = new HashMap<>();
	req.setAttribute("errors", errors); 
		
	leaveReq.validate(errors);
		
	if (!errors.isEmpty()) {
		return FORM_VIEW;
	} //if 
		
	// 회원탈퇴 처리 - DB 
	try {
		leaveService.leave(leaveReq);
			
		HttpSession session = req.getSession(false);
		if (session != null) {
			session.invalidate();
		}
		res.sendRedirect(req.getContextPath() + "/index.jsp?delete=success"); // 아예 메인으로, 로그인 창이 아니라
		return null;			
	} catch (EmailPasswordNotMatchedException e) {
		return FORM_VIEW;
	}
}
```

</div>
</details> 

<details>
<summary>LeaveService.java</summary>
<div markdown="1">

```java
public void leave(LeaveRequest leaveReq) {
		Connection conn = null;
		try {
			conn = ConnectionProvider.getConnection();
			conn.setAutoCommit(false);
			
			 Member member = memberDao.selectById(conn, leaveReq.getEmail()); 
			 if ( !leaveReq.getPassword().equals( member.getM_password() ) ) {
				 JdbcUtil.rollback(conn);
				 throw new EmailPasswordNotMatchedException();
			 }
			 
			memberDao.delete(conn, leaveReq.getEmail());
			
			conn.commit();
		} catch (SQLException | NamingException e) {
			JdbcUtil.rollback(conn); // service의 주기능 : 잘못되면 전체 롤백 
			throw new RuntimeException(e);
		} finally {
			JdbcUtil.close(conn);
		}
	}
```

</div>
</details> 

<details>
<summary>MemberDAO.java</summary>
<div markdown="1">


```java
public Member selectById(Connection conn, String email) throws SQLException {
	PreparedStatement pstmt = null;
	ResultSet rs = null;
	try {
		pstmt = conn.prepareStatement(
				"select * from member where M_email = ?"); 
        
        	/* 코딩 생략 */ 
    }
}//selectById

// delete (계정 삭제, 회원탈퇴)
public void delete(Connection conn, String email) throws SQLException {
	try (PreparedStatement pstmt 
      = conn.prepareStatement("DELETE member WHERE m_email = ?")) {
		pstmt.setString(1, email);
		pstmt.executeUpdate();
	}
} // delete
```
</div>
</details> 


### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">
<br>
<img width="601" alt="회원탈퇴" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/0de8eec2-6e04-4320-b4df-6399aadbfae4">

</div>
</details> 


<hr>


### ✔️  

### 💻 code

<details>
<summary>leaveForm.jsp</summary>
<div markdown="1">

```jsp
<script type="application/javascript" src="https://d2om2e6rfn032x.cloudfront.net/wpa/bundle.app.288ae46796cac762828d.js"></script>
<script>
if (!(window.navigator.userAgent.match(/MSIE|Internet Explorer|Trident/i))) {
   const s = document.createElement('script');
   s.type = 'text/javascript';
   s.src = 'https://appleid.cdn-apple.com/appleauth/static/jsapi/appleid/1/en_US/appleid.auth.js';
   s.charset = 'UTF-8';
   const x = document.querySelector('body');
   x.appendChild(s, x);
}
</script>      
```

</div>
</details> 

### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">
</div>
</details> 



</div>
</details> 
