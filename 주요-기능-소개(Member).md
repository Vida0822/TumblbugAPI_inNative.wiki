



# 📌 Login

### ✔️ 로그인 

* 회원가입 요청 시 매개변수로 넘어온 '이메일, 비밀번호'로 회원 정보 조회
* 조회되는 계정이 없으면 LoginFailException 을 발생시켜 로그인 페이지로 리다이렉트 => 알림창을 띄운다. 
* 비밀번호가 매치하지 않으면 pwFailException 을 발생시켜 로그인 페이지로 리다이렉트 => 알림창을 띄운다. 
* 로그인 성공시 기본적으로 메인페이지로 이동하되 원래 가려던 페이지가 있다면 해당 페이지로 리다이렉트 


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

<br>
<img width="800" alt="로그인" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/bed59692-b675-447a-801b-18ab2d915928">

</div>
</details> 
<hr>

### ✔️ 로그인 필터 

* 로그인을 하지않고 '프로젝트 올리기, 후원하기' 시도시 로그인 페이지로 이동시키는 필터 설정  
* 로그인 성공 시 원래 가려던 페이지로 리다이렉트 

### 💻 code

<details>
<summary> web.xml </summary>
<div markdown="1">


```xml
<filter>
    <filter-name>LoginCheckFilter</filter-name>
    <filter-class>filter.LoginCheckFilter</filter-class>
</filter>
<filter-mapping>
    <filter-name>LoginCheckFilter</filter-name>
    <url-pattern>/makeProject.do</url-pattern>
    <url-pattern>/pay.do</url-pattern>
</filter-mapping>
```

</div>
</details> 



### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">

<img width="500" alt="로그인필터1" src="https://github.com/Vida0822/Tumblbug_Spring-Security-Project/assets/132312673/8ddd742c-2ddd-4a89-a125-5e0c41e8b9fc">

<img width="500" alt="로그인필터2" src="https://github.com/Vida0822/Tumblbug_Spring-Security-Project/assets/132312673/a63de595-4255-4355-ba0e-4e2fa560920d">



<br>
</div>
</details> 
<hr>


### ✔️ 로그아웃 

* 로그아웃 버튼 클릭시 세션을 초기화한다. 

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
<br>
<img width="300" alt="로그아웃" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/687046b5-ed23-4a83-9fef-e1b9cfb7e895">
</div>
</details> 

<hr>

### ✔️ Session 유무에 따라 프로필 메뉴 변경

* <u:isNotLogin> 태그를 활용해 로그인 이전에는 헤더에 로그인 / 회원 가입을 보여준다. 
* <u:isLogin>로그인을 했을 때는 프로필 정보를 수정할 수 있는 프로필 메뉴 버튼을 띄운다.  


### 💻 code

<details>
<summary>main.jsp</summary>
<div markdown="1">


```jsp
<u:isLogin>
	<!--  로그인이 되어있다면 아래 코딩 실행 -->
	<div class="style__UserButtonWrapper-zxsodr-9 idLbRv">
		<div class="style__UserButton-zxsodr-10 csOHNF" id="memberMenu">
            <div class="style__UserText-zxsodr-11 fXtfpK">탁인혁</div>
		</div>
	<!-- 회원메뉴 -->
	<div class="SNB__Wrapper-wpjnaw-1 VIJCO">
		<div class="SNB__MenuList-wpjnaw-2 dBwYuQ">
			<div class="SNB__MenuItem-wpjnaw-3 fBfUv">프로필</div>
			<div class="SNB__MenuItem-wpjnaw-3 fBfUv">응원권</div>
			<div class="SNB__MenuItem-wpjnaw-3 fBfUv">후원현황</div>
			<div class="SNB__MenuItem-wpjnaw-3 fBfUv">관심 프로젝트</div>
			<div class="SNB__MenuItem-wpjnaw-3 fBfUv">팔로우</div>
			<div class="SNB__MenuItemDivider-wpjnaw-4 Tzsws"></div>
			<div class="SNB__MenuItem-wpjnaw-3 fBfUv">알림</div>
			<div class="SNB__MenuItem-wpjnaw-3 fBfUv">메시지</div>
			<div class="SNB__BannerWrapper-wpjnaw-5 ebmLdF">
				<div class="SNB__KakaoBanner-wpjnaw-6 kbsNhP">
					<span>플친 추가하고 <br>프로젝트 추천받기</span>
				</div>
			</div>
			<div class="SNB__BannerWrapper-wpjnaw-5 ebmLdF">
				<div class="SNB__KakaoBannerBlack-wpjnaw-8 jYKuvz">
					<div class="SNB__KakaoIconWrapperBlack-wpjnaw-9 imTRe">
						<image id="image0_2786_249340" width="986" height="600"
					</div>
					<span>창작자 전용 플친! <br>펀딩 성공 꿀팁 받기</span>
				</div>
			</div>
			<div class="SNB__MenuItem-wpjnaw-3 fBfUv">내가 만든 프로젝트</div>
			<div class="SNB__MenuItem-wpjnaw-3 fBfUv" id="settinggo">설정</div>
			<div class="SNB__MenuItem-wpjnaw-3 fBfUv" id="logoutgo">로그아웃</div>
		</div>
	</div>					
</u:isLogin>
<u:notLogin>
	<!--  로그인이 안되어있다면 아래 코딩 실행 -->
	<div class="style__UserButton-zxsodr-10 csOHNF" id="loginButton">
		<div class="fXtfpK" id="loginButton">로그인/회원가입</div>
	</div>
</u:notLogin>
```

</div>
</details>

### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">

<br>

<img width="350"  height="530" alt="로그인o" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/654cc8d5-5d84-4f02-99b3-045267d18720">
<img width="350" alt="로그인x" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/755c4369-f666-4776-8f29-e529b48e1566">

</div>
</details> 





<hr>
<br>
<br>

# 📌 MyPage(회원 정보 수정)

### ✔️ 프로필 편집 


### 💻 code

<details>
<summary>profileForm.jsp</summary>
<div markdown="1">

```jsp
<script type="text/javascript">
$(function() {
    
	$(".idusBtn").on("click", function () {
		var params = "pname=4&param=" + $("input[name=idus_url]").val();
	
        $.ajax({
		       	url: "/tumblbug/settings/settingsProfileSave.ajax" , 
		      	dataType: "json",
		       	data: params,
		       	type: "GET",
		       	cache: false,
		       	success: function ( data, textStatus, jqXHR ){
			       		var value = $("input[name=idus_url]").val();
			       		$(".idus").html( value );
			       		$("p.idus").removeClass("CommonStyled__Empty-bpcmiq-2 hvbYIg");
						             		
			      		if ( !value ) {
			       			$(".idus").html( "등록된 아이디어스 주소가 없습니다." );
			      			$("p.idus").addClass("CommonStyled__Empty-bpcmiq-2 hvbYIg");
						}					             		
			      		$(".idus").show();
						$("#idus").show();
						$("#idus2").hide();
						$("#idus3").hide();
						$("#idus4").hide();	
				},
				error:function ( request, status, error ) {   
                    alert("code:"+request.status+"\n"+"message:"                                                       	  +request.responseText+"\n"+"error:"+error);
				}
			});
		});
	});
</script>
```

</div>
</details> 

<details>
<summary>SettingsProfileModifyHandler.java</summary>
<div markdown="1">

 ```java
@Override
public String process(HttpServletRequest req, HttpServletResponse res) throws Exception {
	Member member = (Member)req.getSession().getAttribute("authUser");
		
	String pname = req.getParameter("pname");
	String parameter = req.getParameter("param");
		
	String currentPW = null;
	String password = null;
	String confimePW = null;
	if ( pname.equals("8") ) {
		currentPW = req.getParameter("currentPW");
		password = req.getParameter("m_pw");
		confimePW = req.getParameter("confirmM_pw");
	}	
	Map<String, Boolean> errors = new HashMap<>();
	req.setAttribute("errors", errors);
		
	try {
		// { "result":1  }
		// { "result":0  }
		String updateNameJson = null;
		if ( pname.equals("8") ) {
			updateNameJson = service.ChangePassword(pname, member.getM_password(), currentPW, password, confimePW, member.getM_email());
		} else {
			updateNameJson = service.updateProfile(pname, parameter,member.getM_email());		 }			
		return updateNameJson;
	} catch (CurrentPasswordNotMatchedException e) {
		errors.put("currentPasswordNotMatched", Boolean.TRUE);
	} catch (UpdatePasswordNotMatchedException e) {
		errors.put("updatePasswordNotMatched", Boolean.TRUE);
	}		
	return null;
}
 ```

</div>
</details> 

<details>
<summary>ModifyProfileService.java</summary>
<div markdown="1">

```java
public String updateProfile(String pname, String parameter, String email) {
		
    Connection conn = null;
	try {
		conn = ConnectionProvider.getConnection();
		conn.setAutoCommit(false);

		String updateJson = memberDao.modifyProfile(conn, pname, parameter, email);				conn.commit();
			
		return updateJson;
	} catch (SQLException e) {
		JdbcUtil.rollback(conn);
		throw new RuntimeException(e);
	} catch (NamingException e) {
		JdbcUtil.rollback(conn);
		e.printStackTrace();
	} finally {
		JdbcUtil.close(conn);
	}
	return null;
}
	
public String ChangePassword(String pname, String originalPW, String currentPW, String password, String confirmPW, String email) {
	Connection conn = null;
	try {
		conn = ConnectionProvider.getConnection();
		conn.setAutoCommit(false);

        if ( !originalPW.equals(currentPW) ) {
			JdbcUtil.rollback(conn);
			throw new CurrentPasswordNotMatchedException();			
		}
		if ( !password.equals(confirmPW) ) {
			JdbcUtil.rollback(conn);
			throw new UpdatePasswordNotMatchedException();
		}
			
		String updateJson = memberDao.modifyProfile(conn, pname, password, email);		
		conn.commit();
			
		return updateJson;
	} catch (SQLException e) {
		JdbcUtil.rollback(conn);
		throw new RuntimeException(e);
	} catch (NamingException e) {
		JdbcUtil.rollback(conn);
		e.printStackTrace();
	} finally {
		JdbcUtil.close(conn);
	}		
	return null;
}
```

</div>
</details> 

<details>
<summary>MemberDAO.java</summary>
<div markdown="1">

```java
// update (계정 정보 수정) 	
public String modifyProfile(Connection conn, String pname, String parameter, String email) throws SQLException {

    String jsonResult = null;
	int rowCount = 0;
		
	String pnameReal = "";
	switch ( Integer.parseInt(pname) ) {
	case 1:
		pnameReal = "m_name";
		break;
	case 2:
		pnameReal = "m_url";
		break;
	case 3:
		pnameReal = "m_intro";
		break;
	case 4:
		pnameReal = "idus_url";
		break;
	case 5:
		pnameReal = "web_url";
		break;
	case 6:
		pnameReal = "m_privacy";
		break;
	case 7:
		pnameReal = "m_email";
		break;
	case 8:
		pnameReal = "m_password";
		break;
	case 9:
		pnameReal = "m_tel";
		break;
	case 10:
		pnameReal = "m_message";
		break;
	case 11:
		pnameReal = "m_up";
		break;
	case 12:
		pnameReal = "m_pro";
		break;
	case 13:
		pnameReal = "m_liked";
		break;
	case 14:
		pnameReal = "m_follow";
		break;
	case 15:
		pnameReal = "m_mk";
		break;
	}	
	try(PreparedStatement pstmt = conn.prepareStatement("UPDATE member SET " + pnameReal + " = ? WHERE m_email = ? ")) {
		pstmt.setString(1, parameter);
		pstmt.setString(2, email);
						
		rowCount = pstmt.executeUpdate();
			
		jsonResult = String.format("{ \"result\":%d }", rowCount);
        System.out.println("jsonResult" + jsonResult);
			
        return jsonResult;
	}
} // modifyProfile
```

</div>
</details>



### 📷 View
<details>
<summary>Image</summary>
<div markdown="1">

<br>
<img width="700" alt="프로필편집" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/b000245c-1898-4b34-af31-fab2b2b28f69">

</div>
</details> 

<hr>

### ✔️ 편집창 띄우기 


### 💻 code

<details>
<summary>notificationForm.jsp</summary>
<div markdown="1">

```jsp
<script type="text/javascript">
$(function() {
	$("#liked2").hide();
	$("#liked3").show();
	$("#liked4").hide();
	$("#liked5").hide();

    if ( ${ authUser.m_liked == 1 } ) {
		$("#checkmark4").show();
		$("input[name=m_liked]").prop("checked", true);
		$(".liked").hide();
		$("#liked3").show();
	} else {
		$("#checkmark4").hide();
		$("input[name=m_liked]").prop("checked", false);
		$(".liked").show();
		$("#liked3").hide();
	}						
	
    $("#liked").on("click", function() {
		$(".liked").hide();
		$("#liked").hide();
		$("#liked2").show();
		$("#liked3").hide();
		$("#liked4").show();
		$("#liked5").show();
	});
		
	$("#liked2").on("click", function() {
		$(".liked").show();
		$("#liked").show();
		$("#liked2").hide();
		$("#liked4").hide();
		$("#liked5").hide();
							
		if ( ${ authUser.m_liked == 1 } ) {
			$("#liked3").show();
			$(".liked").hide();
		} else {
			$("#liked3").hide();
			$(".liked").show();
		}
    }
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

</div>
</details> 

<hr>

### ✔️ 사진 업로드  


### 💻 code

<details>
<summary>ProfilePictureHandler.java</summary>
<div markdown="1">

 ```java
@MultipartConfig(
		location = "C:\\Users\\Default\\Downloads",
		fileSizeThreshold = -1,   
		maxFileSize = 1024*1024*10,
		maxRequestSize = 1024*1024*50*5
)

private String processSubmit(HttpServletRequest request, HttpServletResponse response) throws IOException, ServletException {

    request.setCharacterEncoding("UTF-8");
	response.setContentType("text/html; charset=UTF-8");
	      
    // json 으로 첨부파일 정보를 반환하는 ArrayList
    List<ProfilePicture> list = new ArrayList<>();

	PrintWriter out = response.getWriter();
	String contentType = request.getContentType();      
	
    JSONObject jsonData = new JSONObject();	
    int fileLength = 0;
	     
    //String uploadFolder = "C:\\upload";
	String uploadFolder = request.getSession().getServletContext().getRealPath("upload");
	System.out.println( uploadFolder );
	    
	// ~upload/2023/06/09			parent			child
	File upLoadPath = new File(uploadFolder, getFolder());
	if( !upLoadPath.exists()) upLoadPath.mkdirs();
	      
	if ( contentType != null && contentType.toLowerCase().startsWith("multipart/")) { // 파일 업로드 하러 왔냐?
	  	// 첨부된 파일을 getPart()메서드로  컬렉션으로 얻어오기 
	   	Collection<Part> parts = request.getParts();
	   	for (Part part : parts) {
            
	   		ProfilePicture attachDTO = new ProfilePicture();	            
	    	String paramName = part.getName(); // input type=file의 파라미터명(name속성)
	    	contentType = part.getContentType();
	    		
	    	//System.out.printf("paramName=%s,contentType=%s\n", paramName,contentType );
	    	if( part.getHeader("Content-Disposition").contains("filename=") ) { // 첨부된 파일 있음
	    		String fileName = part.getSubmittedFileName();
	    		long size = part.getSize();
	    		// System.out.printf("fileName=%s, size=%d\n", fileName, size);
	    		attachDTO.setAf_ex_name(fileName);  // ㄱ
	    			
	    		if (size > 0) {
	    			UUID uuid = UUID.randomUUID();
	    			String filePath = String.format("%s\\%s_%s", upLoadPath, uuid.toString(), fileName);
	    			part.write( filePath ); // 파일 저장
	    			part.delete(); // 임시 파일 즉시 삭제
	    			fileLength++;
	                  
	    			attachDTO.setUuid(uuid.toString()) ;  // ㄴ
	                 
	    			// 이미지파일인 경우에는 섬네일 생성
	    			File f = new File(filePath);
	    			if( checkImageType(f) ) { 
	    				FileInputStream fis = new FileInputStream(f);
	    				filePath = String.format("%s\\s_%s_%s", upLoadPath, uuid.toString(), fileName);
	                     
	    				attachDTO.setAf_path(filePath.substring( filePath.indexOf("\\fileUploadPro") ))  ;  // ㄷ
	                     
	    				FileOutputStream thumbnail = new FileOutputStream(filePath);
	    				Thumbnailator.createThumbnail(fis, thumbnail, 250, 250);
	    				thumbnail.close();
	    				fis.close();
	                     
	    				attachDTO.setAf_image("1"); // ㄹ
	    			} // if
	    		} // if
	    	}  // if
	    	list.add(attachDTO); // ㅁ
	    } // for
	}        
	    //jsonData.put("result", fileLength);
	    //out.append(jsonData.toString());     
	    // [{},{},{}]
	JSONArray jsonArray = JSONArray.fromObject(list);
	out.append(jsonArray.toString());
	System.out.println(jsonArray.toString());
	    
	return jsonArray.toString();
}

// 날짜별 파일 저장하기 위한 폴더명 생성함수
private String getFolder() {

    SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
	Date date = new Date();
	String folderName = sdf.format(date); // 2023\\06\\09
		    
	return folderName.replace("-", File.separator);
} // getFolder
		   
// 이미지 여부 체크 함수 -> 이미지면 썸네일 만들것
public boolean checkImageType(File file) {
    try {
		String contentType = Files.probeContentType(file.toPath());
	    System.out.println("> contentType : " + contentType);
		        
	    return contentType.startsWith("image");
	} catch (Exception e) {
		System.out.println("checkImageError");
		e.printStackTrace();
	} // try		
	return false;
} // checkImage
 ```



</div>
</details> 

### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">

<br>

<img width="700" alt="사진업로드" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/17034792-8e1a-4a26-87a2-3c71b808c639">

</div>
</details> 

<hr>

### ✔️ 팔로우  

### 💻 code

<details>
<summary>FollowAjaxHandler.java</summary>
<div markdown="1">

 ```java
@Override
public String process(HttpServletRequest req, HttpServletResponse res) throws Exception {

    Member member = (Member)req.getSession().getAttribute("authUser");
	String pname = req.getParameter("pname");
	String following = req.getParameter("param");
		
	try {
		// { "result":1  }   { "result":0  }
		String updateNameJson = followService.followUpdate(pname,following, member.getM_cd());
		
		return updateNameJson;
	} catch (Exception e) {
		e.printStackTrace();
	}
	return null;
} // process
 ```

</div>
</details> 

<details>
<summary>FollowService.java</summary>
<div markdown="1">

 ```java
public String followUpdate(String pname, String following, String follower) {
	Connection conn = null;
	try {
		conn = ConnectionProvider.getConnection();
		conn.setAutoCommit(false);
		String updateJson = followDao.followModify(conn, pname, following, follower);
		conn.commit();
			
		return updateJson;
	} catch (SQLException e) {
		JdbcUtil.rollback(conn);
		throw new RuntimeException(e);
	} catch (NamingException e) {
		JdbcUtil.rollback(conn);
		e.printStackTrace();
	} finally {
		JdbcUtil.close(conn);
	}		
	return null;
} // addFollow
 ```

</div>
</details> 

<details>
<summary>FollowDAO.java</summary>
<div markdown="1">

 ```java
public String followModify(Connection conn, String pname, String following, String follower) throws SQLException {

    String jsonResult = null;
	int rowCount = 0;
		
	if ( pname.equals("1") ) {
		try(PreparedStatement pstmt = conn.prepareStatement("INSERT INTO follow VALUES ('FLW' || SEQ_FOLLOW.NEXTVAL, ?, ?)")) {
			pstmt.setString(1, following);
			pstmt.setString(2, follower);
				
			rowCount = pstmt.executeUpdate();
				
			jsonResult = String.format("{ \"result\":%d }", rowCount);
			System.out.println("jsonResult" + jsonResult);
				
			return jsonResult;
		} // add	
	} else if ( pname.equals("2") ) {
		try(PreparedStatement pstmt = conn.prepareStatement("DELETE follow WHERE f_following = ? AND f_follower = ?")) {
			pstmt.setString(1, following);
			pstmt.setString(2, follower);
				
			rowCount = pstmt.executeUpdate();
				
			jsonResult = String.format("{ \"result\":%d }", rowCount);
	        System.out.println("jsonResult" + jsonResult);				
	        return jsonResult;
		}
	} // delete		
	return null;
} // followModify
 ```

</div>
</details> 



### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">

<br>
<img width="642" alt="팔로우" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/0292c709-9ef7-44a0-93b1-41f23ed9d408">

</div>
</details> 

<hr>




