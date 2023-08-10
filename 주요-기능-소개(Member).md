



# 📌 Login

### ✔️ 로그인 

* 로그인 시 Ajax를 사용하여 비동기 방식으로 DB에 저장된 ID와 PW를 가져와
  사용자가 입력한 값과 비교해서 값이 일치할 때 로그인 허용   
* 아이디 저장 체크 박스를 체크하고 로그인 시 30분 동안 저장하는 Cookie 생성
* 로그인 성공 시 Session 생성 및 메인 페이지로 이동
  </br></br>

### 💻 code

<details>
<summary>LoginHandler.java</summary>
<div markdown="1">

```java
private String processSubmit(HttpServletRequest req, HttpServletResponse res) throws Exception {
	// 입력값 얻어오기 
	String email = trim(req.getParameter("email"));
	String password = trim(req.getParameter("password"));
	
	// 입력값 유효성 검사 
	Map<String, Boolean> errors = new HashMap<>();
	req.setAttribute("errors", errors);

	// db 작업 - login() -> select() /
	try {
		// User user = loginService.login(id, password);
		Member member = loginService.login(email, password);
		req.getSession().setAttribute("authUser", member);
		String location = req.getContextPath() + "/index.jsp"; // 기본은 메인페이지 
		String referer = null;
		if( ( referer = (String) req.getSession().getAttribute("referer") ) != null ) location = referer;
		res.sendRedirect(location);
		return null;
	} catch (LoginFailException e) {
		errors.put("idOrPwNotMatch", Boolean.TRUE);
		return FORM_VIEW;
		// catch문 바꿔줌
	}catch (pwFailException e) {
		errors.put("pw", Boolean.TRUE);
		return FORM_VIEW;
	}
}//  processSubmit 		
```

</div>
</details> 

<details>
<summary>LoginService.java</summary>
<div markdown="1">

```java
public Member login(String email, String password) {
	try (Connection conn = ConnectionProvider.getConnection()) {
		Member member = memberDao.selectById(conn, email);
		if (member == null) { // 해당 이메일로 계정조회했는데 없을 때 발생하는 에러
			throw new LoginFailException();
		} else if (!member.matchPassword(password)) { //해당 비밀번호가 매치x-> 애러발생
			throw new pwFailException();
		}			
		return member;
	} catch (SQLException | NamingException e) {
		throw new RuntimeException(e);
	}
}  // login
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
        
		pstmt.setString(1, email);
		rs = pstmt.executeQuery();
		Member member = null;
		if (rs.next()) {
			member = new Member(
					rs.getString("m_cd"),
					rs.getString("m_email"), 
					rs.getString("m_password"), 
					rs.getString("m_tel"),
					rs.getString("m_name"),
					rs.getString("m_url"),
					rs.getString("m_intro"),
					rs.getString("idus_url"),
					rs.getString("web_url"),
					rs.getString("m_privacy"),
					rs.getString("m_message"),
					rs.getString("m_up"),
					rs.getString("m_pro"),
					rs.getString("m_liked"),
					rs.getString("m_follow"),
					rs.getString("m_mk")
				);
		}
		return member;
	} finally {
		JdbcUtil.close(rs);
		JdbcUtil.close(pstmt);
	}
}//selectById
```
</div>
</details> 



### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">
</div>
</details> 




<hr>


### ✔️ 로그아웃 

* 회원가입 요청 시 매개변수로 넘어온 '이름, 이메일, 비밀번호'을 받아 회원가입에 필요한 정보를 정리해둔 joinRequest 객체 생성
* 중복 가입을 막기 위해 이메일로 DB에서 회원 정보 조회 후 회원가입 허용. 계정 존재 시 다시 회원가입 페이지로 이동하여 "중복된 계정" 메세지 출력. 
* 회원가입 성공시 메인페이지로 이동
* 및 로그인 시 Ajax를 사용하여 비동기 방식으로 DB에 저장된 ID와 PW를 가져와
  사용자가 입력한 값과 비교해서 값이 일치할 때 로그인 허용   
* 아이디 저장 체크 박스를 체크하고 로그인 시 30분 동안 저장하는 Cookie 생성
* 로그인 성공 시 Session 생성 및 메인 페이지로 이동
  </br></br>

### 💻 code

<details>
<summary>LogoutHandler.java</summary>
<div markdown="1">

```java
@Override
public String process(HttpServletRequest req, HttpServletResponse res) 
throws Exception {
	HttpSession session = req.getSession(false);
	if (session != null) {
		session.invalidate();
	}
	res.sendRedirect(req.getContextPath() + "/listProject.do");
	return null;
}
```

</div>
</details> 

### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">
</div>
</details> 




<hr>
<br>
<br>

# 📌 MyPage(회원 정보 수정)

### ✔️ 프로필 편집 

회원 가입할 때 작성한 이름과 이메일을 DB에서 가져와서 사용자가 입력한 값과 비교를 해서 값이 일치할 때 사용자의 ID를 보여준다.

### 💻 code

<details>
<summary>MemberController.java</summary>
<div markdown="1">
</div>
</details> 
<details>
<summary>MemberServiceImpl.java</summary>
<div markdown="1">
</div>
</details> 
<details>
<summary>memberMapper.xml</summary>
<div markdown="1">
</div>
</details> 




### 📷 View

</div>
</details> 

<hr>


### ✔️ 계정정보 편집 

회원 가입할 때 작성한 이름과 이메일을 DB에서 가져와서 사용자가 입력한 값과 비교를 해서 값이 일치할 때 사용자의 ID를 보여준다.

### 💻 code

<details>
<summary>MemberController.java</summary>
<div markdown="1">
</div>
</details> 
<details>
<summary>MemberServiceImpl.java</summary>
<div markdown="1">
</div>
</details> 
<details>
<summary>memberMapper.xml</summary>
<div markdown="1">
</div>
</details> 



### 📷 View

</div>
</details> 

<hr>



### ✔️ 알림 설정 변경

회원 가입할 때 작성한 이름과 이메일을 DB에서 가져와서 사용자가 입력한 값과 비교를 해서 값이 일치할 때 사용자의 ID를 보여준다.

### 💻 code

<details>
<summary>MemberController.java</summary>
<div markdown="1">
</div>
</details> 
<details>
<summary>MemberServiceImpl.java</summary>
<div markdown="1">
</div>
</details> 
<details>
<summary>memberMapper.xml</summary>
<div markdown="1">
</div>
</details> 



### 📷 View

</div>
</details> 

<hr>

