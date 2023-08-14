

# 📌 메인 페이지

### ✔️ 프로젝트 목록보기 

* DB에 저장된 프로젝트 목록을 '프로젝트 카드(썸네일)' 형태로 반복 출력
* 프로젝트 카드에는 '대표 이미지(1장), 세부 카테고리, 긴 제목, 창작자, 달성률' 정보를 포함
* 인기 프로젝트는 '후원자 수'를 기준으로 내림차순 조회
* 마감임박, 신규 프로젝트는 '시작일&종료일' 기준으로 조회
* 프로젝트 카드 클릭시 상세 및 후원 페이지로 이동 

### 💻 code

<details>
<summary>ListProjectHandler.java</summary>
<div markdown="1">   


```java
// 메인페이지용 
private String processForm(HttpServletRequest request, HttpServletResponse response) {
	FORM_VIEW = "/publicWeb/main.jsp";
		
	Map<String, Boolean> errors = new HashMap<>();
	request.setAttribute("errors", errors);
		
	try (Connection conn = ConnectionProvider.getConnection()) {
			
	// 주목할만한 프로젝트 
	ArrayList<Project> List = projectDao.selectList(conn,0,"");  
	ArrayList<ProjectCard> CardList = listProjectService.getProjectCardList(List) ; 
	request.setAttribute("CardList", CardList);
	if(List==null || CardList==null ) { errors.put("noCardList", Boolean.TRUE);	}		
		
	// 마감임박 
	ArrayList<Project> endList = projectDao.selectList(conn,4,"end");  
	ArrayList<ProjectCard> endCardList = listProjectService.getProjectCardList(endList) ; 
	request.setAttribute("endCardList", endCardList);
	if(endList==null||endCardList==null){errors.put("noendCardList",Boolean.TRUE);}
			
	// 공개예정 
	ArrayList<Project>  soonList = projectDao.selectList(conn,5,"공개예정");  
	ArrayList<ProjectCard> soonCardList =listProjectService.getProjectCardList(soonList); 
	request.setAttribute("soonCardList", soonCardList);
	if(soonCardList==null||soonCardList==null){errors.put("noendCardList",Boolean.TRUE);}
		
	// 신규 
	ArrayList<Project>  newList = projectDao.selectList(conn,4,"new");  
	ArrayList<ProjectCard> newCardList = listProjectService.getProjectCardList(newList) ; 
	request.setAttribute("newCardList", newCardList);
	if(newList==null||newCardList==null){errors.put("nonewCardList", Boolean.TRUE);}
		
	// 인기
	ArrayList<Project>  popList = projectDao.selectList(conn,3,"");  
	ArrayList<ProjectCard> popCardList = listProjectService.getProjectCardList(popList) ; 
	request.setAttribute("popCardList", popCardList);
	if(popList==null||popCardList==null){errors.put("nopopCardList", Boolean.TRUE);}
	
    }catch (Exception e) {
		System.out.println("> ListProjectHandler() processForm() Exception...");
		e.printStackTrace();
	} // trycatch
	return FORM_VIEW;
} // processForm	
```

</div>
</details> 

<details>
<summary>ListProjectService.java</summary>
<div markdown="1">


```java
public ArrayList<ProjectCard> getProjectCardList(ArrayList<Project> projectList){//검색조건 
	try (Connection conn = ConnectionProvider.getConnection()) {
		ArrayList<ProjectCard> projectCardList =  new ArrayList<ProjectCard>(); 		
		Iterator<Project> ir = projectList.iterator();
			
		while(ir.hasNext()) {
			Project project = ir.next(); 
				
            // 대표사진
			File file = fileDao.selectByProCd(conn, project.getPro_cd()); 

			// 세부 카테고리 
			DetailCategory detailCategory
                = detailCategoryDAO.selectByCd(conn, project.getDtl_ctg_code()); 
				
			// 창작자(멤버) 
			Member member = memberDAO.selectByCd(conn, project.getM_cd()); 
				
			// 모인금액 (총결제예정금액, 총후원금) 
			int paySum = payDAO.SumByProCd(conn, project.getPro_cd());  
				
			// 달성률 
			int ach_rate =  (int)((float)paySum/project.getPro_price()*100); 
				
			// 남은기간
			int pro_end = (int) project.getPro_end().getTime()/1000/60/60/24;
			int now = (int) new Date().getTime()/1000/60/60/24;
			int left_days = pro_end - now;
				
			ProjectCard projectCard = new ProjectCard(file,detailCategory,member,project, ach_rate, paySum, left_days) ; 
			projectCardList.add(projectCard);
		} // while 
	return projectCardList; 
	}catch (Exception e) {
		System.out.println("> ListProjectService() Exception...");
		e.printStackTrace();
		return null;
	} // try 
}
```

</div>
</details> 

<details>
<summary>DAO</summary>
<div markdown="1">


```java
// 대표사진 (ProjectDAO.java)
public File selectByProCd(Connection conn, String pro_cd) throws SQLException {
	PreparedStatement pstmt = null;
	ResultSet rs = null;
			
	try {
		String sql = "SELECT * "
					+ "FROM ATT_FILE "
					+ "WHERE pro_cd = ? AND af_rep = 1 ";
		/* 코딩 생략 */ 
    }
}// selectByProCd

// 세부 카테고리 (DetailCategoryDAO)
public DetailCategory selectByCd(Connection conn, String dtl_ctg_code) throws SQLException {
	PreparedStatement pstmt = null;
	ResultSet rs = null;
		
	try {
	String sql = "SELECT * "
			+ "FROM DTL_CTG "
			+ "WHERE DTL_CTG_CODE = ? ";
	/* 코딩 생략 */ 
    }     
}// selectByCd    
    
// 창작자(MemberDAO)
public Member selectByCd(Connection conn, String m_cd) throws SQLException {
	PreparedStatement pstmt = null;
	ResultSet rs = null;
		
	try {
	String sql = "SELECT * "
			+ "FROM MEMBER "
			+ "WHERE m_cd = ? ";
	/* 코딩 생략 */ 
    }
}// selectByCd        
    
// 모인금액 (PayDAO) 
public int SumByProCd(Connection conn, String pro_cd) throws SQLException {
	PreparedStatement pstmt = null;
	ResultSet rs = null;	
	try {
	String sql = "SELECT SUM(sp_total) sum  "
			+ "FROM SP_PAY "
			+ "WHERE pro_cd = ? ";
		/* 코딩 생략 */ 
    }
}// selectByCd       
```

</div>
</details> 



<details>
<summary>main.jsp</summary>
<div markdown="1">   


```jsp
<!-- 프로젝트 목록출력 --> 
<c:forEach var="projectCard" items="${CardList}" end="7">
	<div class="card-wrapper">
		<div class="PbCKnUo">
			<div class="link-wrapper">
				<div class="image-wrapper">			
            	     <!--  이미지  -->
					<a class="kAjPuP" 
                       style="background: url('${projectCard.file.af_path}') center center/cover no-repeat;"
						href="/tumblbug/view.do?pro_cd=${projectCard.project.pro_cd}">						</a>
					<!--  좋아요  -->
					<div class="iUMvsh">
						<button type="button">
							<span>좋아요</span>
						</button>
					</div>
				</div>
			<div class="info-wrapper">
				<dl>
					<dd class="project-sub-info">
						<!--  세부 카테고리 링크 -->
						<span> <a>${projectCard.detailCategory.dtl_ctg_name}</a></span>
						<!-- 창작자 이름  -->
						<span> <a>${projectCard.member.m_name}</a></span>
					</dd>
					<dt>
						<!--  프로젝트 제목 -->
						<a href="/tumblbug/view.do?pro_cd=${projectCard.project.pro_cd}">							<strong>${projectCard.project.pro_long}</strong>
						</a>
					</dt>
				</dl>
					<!--  달성률  -->
					<div class="funding-status">
						<span class="percentage">${projectCard.ach_rate}% 달성</span>
					</div>
				</div>
			</div>
		</div>
	</div>
</c:forEach>
```

</div>
</details> 


### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">
<br>
<img width="600" alt="목록보기" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/8101bc3c-81cd-4057-819f-91943258bf39">

</div>
</details> 

<hr>



### ✔️ 카테고리 상단바 

* 메인 페이지 헤더에 카테고리 드롭다운 토글로 구현 
* 각 카테고리 클릭시 해당 카테고리에 속한 프로젝트 목록조회 
* 검색 페이지에선 슬라이드 형테로 버튼 추가 구현

### 💻 code

<details>
<summary>main.jsp</summary>
<div markdown="1">   


```jsp
<script>
/* 카테고리 메뉴 펼치기 */
// HTML 요소 가져오기
const dropdownTrigger = document.querySelector('.ehJwom');
const dropdownMenu = document.querySelector('.fERaFQ');

// 드롭다운 메뉴 토글 함수
function toggleDropdownMenu() {
	dropdownMenu.classList.toggle('active');
}

// 이벤트 리스너 추가
dropdownTrigger.addEventListener('mouseenter',toggleDropdownMenu);
dropdownTrigger.addEventListener('mouseleave',toggleDropdownMenu);
dropdownMenu.addEventListener('mouseenter', toggleDropdownMenu);
dropdownMenu.addEventListener('mouseleave', toggleDropdownMenu);
    
// 카테고리바 색칠 active
$(function() {
	$(".eubFxh").each(function(i, element) {
		console.log($(element).text());
		console.log("${searchWord}");
		if($(element).text() == "${searchWord}") {
			$(element).parent().addClass("gaHMpa");
			$(element).parent().removeClass("iBuAt");
		}
	});
	$(".GraYbg").each(function(i, element) {
		if ($(".gaHMpa .eubFxh").text() == $(element).text()) {
			$(".kCveEO").addClass("fKSHCz");
			$(".fKSHCz").removeClass("kCveEO");
			$(".EiTcw").addClass("hYCXzt");
			$(".hYCXzt").removeClass("EiTcw");
			$(".EPCSk").css("transform","translate3d(-438.75px, 0px, 0px)");			
		}
	});
});

// 이동 버튼
$(".gmtBcV").on("click", function() {
	if ($(this).hasClass("EiTcw")) {
		$(this).prev().addClass("fKSHCz");
		$(this).prev().removeClass("kCveEO");
		$(this).addClass("hYCXzt");
		$(this).removeClass("EiTcw");
		$(".EPCSk").css("transform","translate3d(-438.75px, 0px, 0px)");
	} else {
		$(this).next().addClass("EiTcw");
		$(this).next().removeClass("hYCXzt");
		$(this).addClass("kCveEO");
		$(this).removeClass("fKSHCz");
		$(".EPCSk").css("transform","translate3d(0px, 0px, 0px)");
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
<img width="500" alt="카테고리드롭다운" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/4300fb62-03d3-495b-936f-9db775f91bb5">
<br>
<img width="500" alt="카테고리2" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/c14cd6dc-1371-4071-8f7e-257bbd679f1f">

</div>
</details> 




<br>



# 📌 검색 페이지

### ✔️ 프로젝트 검색하기 

* 메인 페이지에서 버튼 클릭시 특정 조건으로 조회하는 검색 페이지로 이동 
* DB에 저장된 프로젝트 목록을 '프로젝트 카드(썸네일)' 형태로 반복 출력
* 검색 조건으론 '전체, 카테고리별, 세부 카테고리별, 인기순, 신규순, 마감임박순, 공개 예정' 를 포함
* 프로젝트 카드에 프로젝트 설명, 총 모인 금액, 남은 기간를 추가적으로 출력 
* 프로젝트 카드 클릭시 상세 및 후원 페이지로 이동


### 💻 code

<details>
<summary>main.jsp</summary>
<div markdown="1">   


```jsp
<script>
// 카테고리(1) 클릭 이동
$(".iBuAt").on("click", function(event) {
	pageGoPost({
		url : "/tumblbug/listProject.do", //이동할 페이지
		target : "_self",
		vals : [ //전달할 인수들
		[ "searchCondition", 1 ],
		[ "searchWord", $(this).find(".eubFxh").text() ] ]
	}); // pageGoPost
});
    
// 세부 카테고리(2)
$(".project-sub-info span a").on("click", function(event) {
	pageGoPost({
		url : "/tumblbug/listProject.do", //이동할 페이지
		target : "_self",
		vals : [ [ "searchCondition", 2 ], [ "searchWord", $(this).text() ] ]
	}); // pageGoPost
}); // click    
    
// 인기(3),신규(4),마감임박(4), 공개예정(5)  
$(".ehJwom.effect_hover").on("click",function(event) {
	var searchCondition;
	var searchWord;

	// 클릭한 요소에 따라 searchCondition과 searchWord 설정
	if ($(this).text() === "홈") {
		location.href="/tumblbug/listProject.do";
	} else {			
		if ($(this).text() === "인기"){searchCondition = 3;
		} else if ($(this).text() === "신규"){searchCondition = 4;searchWord = "new";
		} else if ($(this).text() === "마감임박"){searchCondition = 4;searchWord = "end";
		} else if ($(this).text() === "공개예정"){searchCondition=5;searchWord="공개예정";}
        
		pageGoPost({
			url : "/tumblbug/listProject.do", //이동할 페이지
			target : "_self",
			vals : [ //전달할 인수들
			[ "searchCondition", searchCondition ],
			[ "searchWord", searchWord ] ]
		}); // pageGoPost
	} // else 
}); // click
    
// 검색어(6)     
$("input.jPMsmJ").on("keydown",function() {
	if (event.which == 13) {
		pageGoPost({
			url : "/tumblbug/listProject.do", //이동할 페이지
			target : "_self",
			vals : [ //전달할 인수들
				[ "searchCondition", 6 ],
				[ "searchWord", $(this).text() ] ]
		}); // pageGoPost
	} //if
}); // keydown
	
$("svg.dtngnQ").on("click",function() {
	pageGoPost({
		url : "/tumblbug/listProject.do", //이동할 페이지
		target : "_self",
		vals : [ //전달할 인수들
		[ "searchCondition", 6 ],
		[ "searchWord", $("input.jPMsmJ").text() ] ]
	}); // pageGoPost
}); // click
</script>
```

</div>
</details> 



<details>
<summary>ListProjectHandler.java</summary>
<div markdown="1">   


```java
// 검색 페이지 용 
public String processSubmit(HttpServletRequest request, HttpServletResponse response) throws Exception {
		
	FORM_VIEW = "/WEB-INF/view/search.jsp";
		
	Map<String, Boolean> errors = new HashMap<>();
	request.setAttribute("errors", errors);

	try (Connection conn = ConnectionProvider.getConnection()) {

		// 프로젝트 카드 조회 
		String searchWord ;  
		int searchCondition ;
		try {
			searchWord =  request.getParameter("searchWord"); 
			System.out.println("searchWord 파라미터 잘 받아옴");
			System.out.println(searchWord);
		} catch (Exception e) {
			searchWord="";
		} // try-catch 
		try {
		  	searchCondition = Integer.parseInt(request.getParameter("searchCondition") );
			System.out.println("searchCondition 파라미터 잘 받아옴");
		}catch (Exception e) {
			searchCondition=0; 
		}					
		// 프로젝트 카드 만들기 
		ArrayList<Project> projectList = projectDao.selectList(conn,searchCondition,searchWord);  
		ArrayList<ProjectCard> projectCardList = listProjectService.getProjectCardList(projectList) ; 
			
		request.setAttribute("searchCondition", searchCondition);
		request.setAttribute("searchWord", searchWord);
			
		if(projectList==null || projectCardList==null ) { 
			errors.put("noProject", Boolean.TRUE);
			return FORM_VIEW; 
		}			
		int projectCount = projectCardList.size() ; 
			
		request.setAttribute("projectCardList", projectCardList);
		request.setAttribute("projectCount", projectCount);
			
		return FORM_VIEW; 
        
	}catch (Exception e) {
		System.out.println("> ListProjectHandler() processSubmit() Exception...");
		e.printStackTrace();
		return null;
	} // try 
}// processSubmit
```

</div>
</details> 

<details>
<summary>ListProjectService.java</summary>
<div markdown="1">


```java
public ArrayList<ProjectCard> getProjectCardList(ArrayList<Project> projectList){//검색조건 
	try (Connection conn = ConnectionProvider.getConnection()) {
		ArrayList<ProjectCard> projectCardList =  new ArrayList<ProjectCard>(); 		
		Iterator<Project> ir = projectList.iterator();
			
		while(ir.hasNext()) {
			Project project = ir.next(); 
				
            // 대표사진
			File file = fileDao.selectByProCd(conn, project.getPro_cd()); 

			// 세부 카테고리 
			DetailCategory detailCategory
                = detailCategoryDAO.selectByCd(conn, project.getDtl_ctg_code()); 
				
			// 창작자(멤버) 
			Member member = memberDAO.selectByCd(conn, project.getM_cd()); 
				
			// 모인금액 (총결제예정금액, 총후원금) 
			int paySum = payDAO.SumByProCd(conn, project.getPro_cd());  
				
			// 달성률 
			int ach_rate =  (int)((float)paySum/project.getPro_price()*100); 
				
			// 남은기간
			int pro_end = (int) project.getPro_end().getTime()/1000/60/60/24;
			int now = (int) new Date().getTime()/1000/60/60/24;
			int left_days = pro_end - now;
				
			ProjectCard projectCard = new ProjectCard(file,detailCategory,member,project, ach_rate, paySum, left_days) ; 
			projectCardList.add(projectCard);
		} // while 
	return projectCardList; 
	}catch (Exception e) {
		System.out.println("> ListProjectService() Exception...");
		e.printStackTrace();
		return null;
	} // try 
}
```

</div>
</details> 

<details>
<summary>ProjectDAO.java</summary>
<div markdown="1">


```java
public ArrayList<Project> selectList(Connection conn, int searchCondition, String searchWord) throws SQLException {
	// searchWord? = 세부카테고리코드 
	ArrayList<Project> list = null;
	Project dto = null;
	String sql = "SELECT p.* "
			+ "FROM project p "; 

	if(searchWord!=null) {	
		switch(searchCondition) {
		case 0 :
			sql+= "ORDER BY TO_NUMBER(SUBSTR(pro_cd,4)) ASC ";
			break; 
		case 1 : // 카테고리별 
			if (searchWord.equals("전체")) {
				sql+= "ORDER BY TO_NUMBER(SUBSTR(pro_cd,4)) ASC ";
			} else {
			sql+= "LEFT JOIN DTL_CTG d on p.DTL_CTG_CODE = d.DTL_CTG_CODE "
					+"LEFT JOIN CTG c on d.CTG_CODE = c.CTG_CODE "
					+"WHERE CTG_NAME LIKE '%" + searchWord + "%' ";
			}
			break; 
		case 2 :  // 세부 카테고리별 
			sql+= "LEFT JOIN DTL_CTG d on p.DTL_CTG_CODE = d.DTL_CTG_CODE "
					+"WHERE DTL_CTG_NAME LIKE '%" + searchWord + "%' "; 
			break;
		case 3 : // 인기( 후원자수 ) 
			sql+= "ORDER BY pro_sup DESC NULLS LAST "; 
			break; 
		case 4 : //  시기별 (신규 , 마감임박) 
			sql += "WHERE PRO_STATUS = '진행중' "; 						
			if(searchWord.equals("new")) {
				sql += "ORDER BY pro_start DESC "; 
			}else if(searchWord.equals("end")) {
				sql += "ORDER BY pro_end ASC "; 
			} // if 
			break;
		case 5 : // 상태별 
			sql+= "WHERE PRO_STATUS LIKE '%" + searchWord + "%' ";   // 테스트 필요  
			break;
		case 6 :  // 검색어별 
			if(!searchWord.isBlank()) { // 테스트 
				sql+= "WHERE PRO_LONG LIKE '%" + searchWord + "%' "
			            + " OR PRO_SHORT LIKE '%" + searchWord + "%' "
			            + " OR PRO_SM LIKE '%" + searchWord + "%' "
			            + " OR M_NAME LIKE '%" + searchWord + "%' " ;  
			}
			break;
		case 7 :  // 멤버별 
			sql+= "LEFT JOIN member m on p.m_cd = m.m_cd  "
					+ "WHERE M_CD LIKE '%" + searchWord + "%' ";  // ex) 다른 창작자 
			break;
		}  // switch 
	} // if 
    
	/* 코딩 생략 : ArrayList<Project> 반환 */ 
    
} // selectList()
```

</div>
</details> 



### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">

<br>
<img width="600" alt="검색하기" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/d777c503-a275-454d-a57f-a5d78da2aa20">

</div>
</details> 


<details>
<summary>search.jsp</summary>
<div markdown="1">   


```jsp
<c:choose>
<c:when test="${not empty projectCardList}">
	<span>${projectCount}</span>개의 프로젝트가 있습니다.
		<c:forEach var="projectCard" items="${projectCardList}" varStatus="status">
			<div id="image" class="image-wrapper">
				<a href="/tumblbug/view.do?pro_cd=${projectCard.project.pro_cd}" style="background: url('${projectCard.file.af_path}') center center/cover no-repeat;">					</a>
				<c:if test="${searchCondition != 5}">
					<button type="button" class="gylNpn"><span>좋아요</span></button>
				</c:if>										
			</div>
			<div id="info" class="kfeTrp">
				<dl>
					<dd class="project-sub-info">
						<span><a>${projectCard.detailCategory.dtl_ctg_name}</a></span>
						<span><a>${projectCard.member.m_name}</a></span>
					</dd>
					<dt>
						<a href="/tumblbug/view.do?pro_cd=${projectCard.project.pro_cd}">
                            ${projectCard.project.pro_long}
                        </a>
					</dt>
					<dd class="project-desc">
                        ${projectCard.project.pro_sm}
                    </dd>
				</dl>
				<c:choose>
					<c:when test="${searchCondition != 5}">
						<c:choose>
							<c:when test="${projectCard.left_days != 0}">
								<div class="hjCxPX">
							</c:when>
							<c:otherwise>
								<div class="cbYQQp">
							</c:otherwise>
						</c:choose>
						<span class="ivYcvj">${projectCard.ach_rate}%</span>
                        <span class="funding-amount">
                          <em>
                            <fmt:formatNumber 
                                  value="${projectCard.paySum}" pattern="#,###" />
                           </em>원
                         </span>
						<c:choose>
							<c:when test="${projectCard.left_days != 0}">
                               ${projectCard.left_days}일 남음							
							</c:when>
							<c:otherwise>
								오늘마감
							</c:otherwise>
						</c:choose>
						<div class="GaGeBaR sTaTuS${status.count}"></div>										<script>																					$(".sTaTuS${status.count}")
                                   .css("width","${projectCard.ach_rate}%")
						</script>
					</c:when>
					<c:otherwise>
						<p>0명 알림신청 중</p>
						<button class="fAYvWN"><span>알림신청</span></button>
					</c:otherwise>
				</c:choose>
			</div>
		</c:forEach>
		<span style="font-size: 0px;"></span>
	</c:when>
	<c:otherwise>
		<div>0</div>개의 프로젝트가 있습니다.
		<div>발견된 프로젝트가 없습니다.</div>
	</c:otherwise>
</c:choose>
```

</div>
</details> 

<hr>



### ✔️ 달성률 바 

* 100%를 기준으로 해당 프로젝트의 달셩률로 막대바를 채움 
* 달성률 만큼 막대바 안의 색칠 부분의 width 속성 설정

### 💻 code

<details>
<summary>search.jsp</summary>
<div markdown="1">   


```jsp
<div class="GaGeBaR sTaTuS${status.count}"></div>										<script>																					$(".sTaTuS${status.count}").css("width","${projectCard.ach_rate}%")
</script>
```

</div>
</details> 



### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">

<br>
<img width="600" alt="달성률바" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/24702f76-6779-446a-934e-58c7c8584696">

</div>
</details> 


<hr>

