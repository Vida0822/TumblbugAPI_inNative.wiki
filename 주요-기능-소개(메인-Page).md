

# 📌 메인 페이지

### ✔️ 프로젝트 목록보기 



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



### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">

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

<hr>



### ✔️ 카테고리 상단바 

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



</div>
</details> 


<hr>

