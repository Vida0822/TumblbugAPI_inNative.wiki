# 📌 상세 페이지

### ✔️ 프로젝트 상세보기 

* 가장 많은 정보가 담긴 상세 페이지는 4개의 섹션(프로젝트 기본 정보, 프로젝트 설명, 창작자 정보, 선물 목록)으로 나누어 정보 관리  
* 프로젝트 기본정보에는 '세부 카테고리, 긴 제목, 대표이미지, 모인금액, 달성률, 모인금액, 후원자수, 목표금액, 시작일, 종료일, 결제 예상일' 정보가 포함 
* 프로젝트 설명에는 '프로젝트 계획, 정책'이 포함
* 창작자 정보에는 '이름, 회원사진,  마지막 로그인 시간, 창작자 소개' 가 포함 
* 해당 프로젝트의 선물 목록을 DB에서 조회해, 각 선물별 '후원자수, 남는 선물개수, 선물가격, 선물 설명,  아이템 목록' 반복 출력 
* 구매할 선물을 선택하면 후원 및 결제 페이지로 이동 


### 💻 code
<details>
<summary>ViewHandler.java</summary>
<div markdown="1">   

```java
public String process(HttpServletRequest request, HttpServletResponse response) 
throws Exception {		
	Map<String, Boolean> errors = new HashMap<>();
	request.setAttribute("errors", errors);
			
	String pro_cd = request.getParameter("pro_cd") ; 
			
	try (Connection conn = ConnectionProvider.getConnection()) {	
		Project project = projectDao.selectByCd(conn, pro_cd) ; // 프로젝트 객체 얻어와서 
				
		ViewInfo viewInfo = viewProjectService.getViewInfo(conn,project) ;//section 1 정보 
		ArrayList<File> imageFiles = fileDAO.selectAllByPro_cd(conn,project.getPro_cd()); 
		ViewPlan viewPlan = viewProjectService.getViewPlan(conn, project) ; 
	 	ViewCreator viewCreator = viewProjectService.getViewCreator(conn, project) ; 
								
		ArrayList<Gift> giftList = giftDao.selectList(conn , project);
		ArrayList<GiftCard> giftCards = viewProjectService.getGiftCard(conn, giftList) ; 
				
		request.setAttribute("viewInfo", viewInfo);
		request.setAttribute("imageFiles", imageFiles);
		request.setAttribute("viewPlan", viewPlan);
		request.setAttribute("viewCreator", viewCreator);
		request.setAttribute("giftCards", giftCards); 
		request.setAttribute("pro_cd", pro_cd);
								 
		return FORM_VIEW; 
            
	}catch (Exception e) {
		System.out.println("> ViewHandler() processSubmit() Exception...");
		e.printStackTrace();
		return null;
	} // try 
}// process
```

</div>
</details> 

</br>




<details>
<summary>ViewInfo</summary>
<div markdown="1">

<br>

* ViewProjectService.java

```java
public ViewInfo getViewInfo(Connection conn, Project project)  {
	ViewInfo viewInfo  = null; // 결과 객체 
			
	DetailCategory detailCategory = null;
	String pro_long = null ; 
	ArrayList<File> imageFiles = null ;
	int paySum=0; 
	int ach_rate =0 ; 
	int left_days =0 ; 
	int pro_sup =0; 
	int pro_price =0 ; 
	Date pro_start = null; 
	Date pro_end = null;
	Date pay_date = null ;
					
	try {
	// 세부 카테고리 이름 
		detailCategory = detailCategoryDao.selectByProCd(conn, project.getPro_cd());	
	// 긴제목
		pro_long = project.getPro_long();
	// 대표이미지 
		imageFiles = fileDAO.selectAllByPro_cd(conn, project.getPro_cd()); 			
	// 모인금액 
		paySum = payDAO.SumByProCd(conn, project.getPro_cd()); 			
	// 달성률
		ach_rate =(int)(paySum/(float)project.getPro_price()*100);  	
	// 남은기간 
		left_days = (int)((project.getPro_end().getTime() - new Date().getTime())/1000/60/60/24)+1;			
	// 후원자수 
		pro_sup = project.getPro_sup(); 			
	// 목표금액
		pro_price = project.getPro_price(); 			
	// 시작일 
		pro_start = project.getPro_start();			
	// 종료일 
		pro_end = project.getPro_end(); 			
	// 결제 예상일 = 종료일 + 하루 
		long oneday = 24L * 60 * 60 * 1000 ; 
		pay_date = new Date( pro_end.getTime() +oneday); 

	} catch (SQLException e) {
		System.out.println("getViewInfo() 쿼리작업 진행 중 오류발생  ");
		e.printStackTrace();
	}			
	return new ViewInfo(detailCategory, pro_long,imageFiles,(int)paySum, ach_rate
                           , left_days,pro_sup,pro_price, pro_start, pro_end, pay_date);

} //  getViewInfo
```


* DAO.java

```java
// 프로젝트 객체 (ProjectDAO)	
public Project selectByCd(Connection conn, String pro_cd) throws SQLException {
	PreparedStatement pstmt = null;
	ResultSet rs = null;
		
	try {
		String sql = "SELECT * "
			+ "FROM project "
					+ "WHERE pro_cd =? " ; 
       /* 코딩 생략 (Project) */ 
    }
}        

// 프로젝트 이미지 (FileDAO)
public ArrayList<File> selectAllByPro_cd(Connection conn, String pro_cd) throws SQLException {
	ArrayList<File> list = null;
	File dto = null;
			
	try {
		String sql = "SELECT * "
				+ "FROM ATT_FILE "
				+ "WHERE pro_cd = ? ";
      /* 코딩 생략 (DetailCategory) */ 
    }
}
// 세부 카테고리 (DetailCategoryDAO)
public DetailCategory selectByProCd(Connection conn, String pro_cd) throws SQLException {
	PreparedStatement pstmt = null;
	ResultSet rs = null;
		
	try {
		String sql = "SELECT d.* "
				+ "FROM PROJECT p JOIN DTL_CTG d ON p.dtl_ctg_code = d.dtl_ctg_code "
				+ "WHERE PRO_CD = ? ";
        /* 코딩 생략 (DetailCategory) */ 
    }
}


// 모인금액 (PayDAO)
public int SumByProCd(Connection conn, String pro_cd) throws SQLException {
	PreparedStatement pstmt = null;
	ResultSet rs = null;
		
	try {
	String sql = "SELECT SUM(sp_total) sum  "
			+ "FROM SP_PAY "
			+ "WHERE pro_cd = ? ";
	  /* 코딩 생략 (DetailCategory) */ 
    }
}
```




* view.jsp

```jsp
<div class="ProjectIntroduction__StatusTitle-sc-1o2ojgb-13 deuGqH">모인금액</div>
	<div class="ProjectIntroduction__StatusValue-sc-1o2ojgb-14 gMNqnP">
<span><fmt:formatNumber value="${viewInfo.paySum}" pattern="#,###"/>원</span>
<span class="hcxUDh">${viewInfo.ach_rate}%</span>
        
<div class="ProjectIntroduction__StatusTitle-sc-1o2ojgb-13 deuGqH">남은시간</div>
	<div class="gMNqnP"> ${viewInfo.left_days}일</div>
</div>
<div class="ProjectIntroduction__StatusTitle-sc-1o2ojgb-13 deuGqH">후원자</div>
	<div class="gMNqnP">${viewInfo.pro_sup}명</div>
</div>

<dl class="FundingInformation__InfoItem-cjd67l-2 jpWwDl">
	<dt class="FundingInformation__Title-cjd67l-3 hyqDdj">목표금액</dt>
		<dd class="FundingInformation__Desc-cjd67l-4 hiQvph">
			<fmt:formatNumber value="${viewInfo.pro_price}" pattern="#,###" /> 원
		</dd>
    </dt>
</dl>
<dl class="FundingInformation__InfoItem-cjd67l-2 jpWwDl">
	<dt class="FundingInformation__Title-cjd67l-3 hyqDdj">펀딩 기간</dt>
		<dd class="FundingInformation__Desc-cjd67l-4 hiQvph">
			<fmt:formatDate value="${viewInfo.pro_start}" pattern="yyyy.MM.dd" />
				~
			<fmt:formatDate value="${viewInfo.pro_end}" pattern="yyyy.MM.dd" />
			<span class="FundingInformation__DdayLabel-cjd67l-5 hyEFUc">${viewInfo.left_days}일 남음</span>
		</dd>
	</dt>
</dl>
<dl class="FundingInformation__InfoItem-cjd67l-2 jpWwDl">
	<dt class="FundingInformation__Title-cjd67l-3 hyqDdj">결제</dt>
		<dd class="FundingInformation__Desc-cjd67l-4 hiQvph">
		목표금액 달성시 <fmt:formatDate value="${viewInfo.pay_date}" pattern="yyyy.MM.dd" /> 에 결제 진행
		</dd>
    </dt>
</dl>
```



</div>
</details> 

</br>

<details>
<summary>ViewCreator</summary>
<div markdown="1">
<br>

* ViewProjectService.java

```java
public ViewCreator getViewCreator(Connection conn, Project project)  {
		
	Member member = null ; 
	File creatorPhoto = null; 
	int lastSession = 0 ; 
	String pro_ct_intro = null; ; 
		
	try {
	// 회원이름 (위한 멤버객체) 
		member = memberDao.selectByCd(conn, project.getM_cd()) ; 		
	// 회원사진 
		creatorPhoto = fileDAO.selectByMemCd(conn, project.getM_cd()); 		
	// 마지막 로그인 시간 
		lastSession = 3; 		
	// 창작자 소개 
		pro_ct_intro = project.getPro_ct_intro(); 		
	}catch (SQLException e) {
		System.out.println("getViewInfo() 쿼리작업 진행 중 오류발생  ");
	} 	
	return new ViewCreator(member, creatorPhoto, lastSession, pro_ct_intro);   
} // getViewCreator
```


* DAO.java

```java
// 창작자(MemberDAO)	
public Member selectByCd(Connection conn, String m_cd) throws SQLException {
	PreparedStatement pstmt = null;
	ResultSet rs = null;
		
	try {
		String sql = "SELECT * "
				+ "FROM MEMBER "
				+ "WHERE m_cd = ? ";
	  /* 코딩 생략 (DetailCategory) */ 
    }
}        

// 창작자 사진(FileDAO)
public File selectByMemCd(Connection conn, String m_cd) throws SQLException {
	PreparedStatement pstmt = null;
	ResultSet rs = null;
		
	try {
		String sql = "SELECT * "
				+ "FROM ATT_FILE "
				+ "WHERE m_cd = ? ";
     /* 코딩 생략 (DetailCategory) */ 
    }
}        
```


</br>


* view.jsp


```jsp
<div class="style__CreatorCardLabel-zdrmr6-7 dmVSrK">창작자 소개</div>
	<a target="_blank" href="창작자조회.do?m_cd=${viewCreator.member.m_cd}">
		<span class="profileImage"></span>
    </a>
	<div class="style__TopWrap-zdrmr6-11 jzUMVs">
		<a target="_blank" href="창작자조회.do?m_cd=${viewCreator.member.m_cd}">
			<span class="fbGokX">${viewCreator.member.m_name}</span>
        </a>
	</div>
	<div class="style__BottomWrap-zdrmr6-13 cJcdlm">
		<div class="style__CreatorStats-zdrmr6-14 gbaRwX">
			<span>마지막 로그인</span> <b> ${viewCreator.lastSession} 시간 전</b>
		</div>
	</div>
<div class="style__CreatorBiography-zdrmr6-15 gCgNNm">${viewCreator.pro_ct_intro}</div>
```

</div>
</details> 


<details>
<summary>ViewPlan</summary>
<div markdown="1">
<br>

* ViewProjectService.java

```java
public ViewPlan getViewPlan(Connection conn, Project project) {
			
	Plan projectPlan = null ; 
	Policy policy = null ;
			
	try {
		projectPlan = planDao.selectByCd(conn, project.getPro_cd()); 
		policy = policyDao.selectByCd(conn, project.getPro_cd()); 
	}catch (Exception e) {
		System.out.println("getViewPlan() 쿼리작업 진행 중 오류발생  ");
	}   
	return new ViewPlan(projectPlan,policy) ; 
} // getViewPlan
```


* DAO.java

```java
// 프로젝트 계획 (PlanDAO)
public Plan selectByCd(Connection conn, String pro_cd) throws Exception { 
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		
		try {
			String sql = "SELECT * "
					+ "FROM PROJECT_PLAN "
					+  "WHERE pro_cd =? " ; 
     /* 코딩 생략 (Plan) */ 
    }
}                    
// 프로젝트 정책 (PolicyDAO)            		
public Policy selectByCd(Connection conn, String pro_cd) throws SQLException { 
			PreparedStatement pstmt = null;
			ResultSet rs = null;
			
			try {
				String sql = "SELECT * "
						+ "FROM TAS "
						+  "WHERE pro_cd =? " ; 
     /* 코딩 생략 (Policy) */ 
    }
}                   
```

* view.jsp
```jsp
<div class="style__StoryCardInner-qkz7cf-1 RYxUo">
	<div id="purpose" class="style__StorySection-qkz7cf-7 eRgkPx">
		<div class="style__StorySectionTitle-qkz7cf-6 indCjw">프로젝트 소개</div>
		${viewPlan.projectPlan.pp_intro}
	</div>
	<div id="budget" class="style__StorySection-qkz7cf-7 eRgkPx">
		<div class="style__StorySectionTitle-qkz7cf-6 indCjw">프로젝트 예산</div>
		${viewPlan.projectPlan.pp_budget}
	</div>
	<div id="schedule" class="style__StorySection-qkz7cf-7 eRgkPx">
		<div class="style__StorySectionTitle-qkz7cf-6 indCjw">프로젝트 일정</div>
		${viewPlan.projectPlan.pp_schd}
	</div>
	<div id="introduction" class="style__StorySection-qkz7cf-7 eRgkPx">
		<div class="style__StorySectionTitle-qkz7cf-6 indCjw">프로젝트 팀 소개</div>
		${viewPlan.projectPlan.pp_tintro}
	</div>
	<div id="rewardsDescription" class="style__StorySection-qkz7cf-7 eRgkPx">
		<div class="style__StorySectionTitle-qkz7cf-6 indCjw">선물 설명</div>
		${viewPlan.projectPlan.pp_gift}
	</div>
	<div id="refundExchangePolicy" class="style__StorySection-qkz7cf-7 eRgkPx">
		<div class="style__StorySectionTitle-qkz7cf-6 indCjw">신뢰와 안전</div>
		<div class="kddiiI">크라우드 펀딩에 대한 안내</div>
		<dl>
			<dt>
				<img src="/wpa/1f66831ec9af8b200c2861bccde76bd5.png"
				alt="">후원은 구매가 아닌 창의적인 계획에 자금을 지원하는 일입니다.
			</dt>
			<dd>전자상거래법상 통신판매는 소비자의 청약 전 규격, 제조연월일 등 구체적인 상품정보가 제공 가능한 것을 대상으로 합니다. 따라서 텀블벅에서의 후원은 통신판매에 해당하지 않고, 전자상거래법 및 소비자보호규정(수령 후 7일 내 청약철회 등)이 적용되지 않습니다.
           </dd>
		</dl>
		<dl>
			<dt>
				<img src="/wpa/0a4ed12c1a38cc261a6ec633931e12b3.png" alt="">
            	프로젝트는 계획과 달리 진행될 수 있습니다.
			</dt>
			<dd>예상을 뛰어넘는 멋진 결과가 나올 수 있지만 진행 과정에서 계획이 지연, 변경되거나 무산될 수도 있습니다. 본 프로젝트를 완수할 책임과 권리는 창작자에게 있습니다.
            </dd>
		</dl>
	</div>
	<div class="style__PolicyWrap-qkz7cf-10 eMPiYz refundPolicy">
		<div class="style__SectionSubTitle-qkz7cf-9 kddiiI">프로젝트 정책</div>
		<div class="policyContents">${viewPlan.policy.tas_policy}</div>
	</div>
	<div class="style__PolicyWrap-qkz7cf-10 eMPiYz refundPolicy">
		<div class="style__SectionSubTitle-qkz7cf-9 kddiiI">예상되는 어려움</div>
		<div class="policyContents">${viewPlan.policy.tas_exc}</div>
	</div>
</div>
```

</div>
</details>




<details>
<summary>GiftCards</summary>
<div markdown="1">
<br>

* ViewProjectService.java

```java
public ArrayList<GiftCard> getGiftCard(Connection conn, ArrayList<Gift> giftList)  {
			
	ArrayList<GiftCard> giftCards = new ArrayList<GiftCard>() ;  // 결과값 List 
	Iterator<Gift> ir = giftList.iterator(); 
			
	while(ir.hasNext()) {
				
		Gift gift = ir.next(); 
		int buyAmount =0 ; 
		int leftAmount =0; 
		int gift_min =0 ;
		String gift_desc = null ; 
		ArrayList<ItemSet> items  = null; 
				
		try {
		// 선물별 후원자수 
			buyAmount = payDAO.countByGiftCd(conn, gift.getGift_cd()) ; 	
		// 남는 선물개수 
			leftAmount = gift.getGift_amount() - buyAmount ; 		
		// 선물가격 
			gift_min = gift.getGift_min(); 
		// 선물 설명 
			gift_desc = gift.getGift_desc(); 				
		// 아이템 목록 : 아이템 설정 테이블에서 '선물코드'로 조회 
			items = itemSetDAO.selectByGiftCd(conn, gift.getGift_cd()); 				
		}catch (Exception e) {
			System.out.println("getGiftCard() 쿼리작업 진행 중 오류발생  ");
		}
		GiftCard giftCard 
            = new GiftCard (gift,buyAmount,leftAmount,gift_min,gift_desc,items) ; 
		giftCards.add(giftCard) ; 
		} // while			
	return giftCards ; 
} // getViewPresent
```


* DAO.java

```java
// 프로젝트 별 선물목록 (GiftDAO)
public ArrayList<Gift> selectList(Connection conn, Project project ) throws SQLException{
	ArrayList<Gift> list = null;
	Gift dto = null;
		
	try {
		String sql = "SELECT * "
				+ "FROM GIFT "
				+ "WHERE pro_cd=? ";
     /* 코딩 생략 (Gifts) */ 
    }
}           		

// 선물별 후원 건수 (PayDAO)
public int countByGiftCd(Connection conn, String gift_cd) throws SQLException {
	PreparedStatement pstmt = null;
	ResultSet rs = null;
		
	try {
		String sql = "SELECT Count(*) count  "
				+ "FROM SP_PAY "
				+ "WHERE gift_cd = ? ";
     /* 코딩 생략 */ 
    }
}        

// 선물별 아이템 목록 (ItenSetDAO)            
public ArrayList<ItemSet> selectByGiftCd(Connection conn,String gift_cd) throws SQLException {
		
	ArrayList<ItemSet> list = null ; 
	ItemSet dto = null; 
		
	String sql ="SELECT item_set_cd, item_cnt, gift_cd, s.item_cd, item_name "
			+ "FROM item_set s "
			+ "LEFT JOIN item i ON s.item_cd = i.item_cd "
			+ "WHERE gift_cd = ? " ; 
     	/* 코딩 생략 (Items) */ 
    }
}           
```



* view.jsp
```jsp
<div id="giftSelect" class="Rewards__RewardsLabel-kxhggz-3 hgFOaN">선물 선택</div>
	<c:forEach var="giftCard" items="${giftCards}" varStatus="status">
		<section direction="right" class="ehQhai">
			<div class="RewardCard__RewardHeader-sc-11jni8b-5 jeVDzr"
               <c:if test="${status.first}">style="display: none;"</c:if>>
			   <span class="cMOTuF">${giftCard.buyAmount}명이 선택</span>
			</div>
			<div class="sub-wrapper">
				<fmt:formatNumber value="${giftCard.gift_min}" pattern="#,###"/> 원 +
				<div class="bRlMcL"> ${giftCard.gift_desc}</div>
			</div>
			<ul class="RewardCard__Items-sc-11jni8b-14 cNnvBP"
				<c:if test="${status.first}"> style="display: none;" </c:if>>
				<c:forEach var="item" items="${giftCard.items}">
					<li class="bpVZwd">&lt;${item.item_name}&gt;&nbsp;
                        <span>( x ${item.item_cnt})</span></li>
				</c:forEach>
			</ul>
		</section>
		<section direction="right" class="gcTNai">
			<div class="RewardCard__RewardHeader-sc-11jni8b-5 eHaKBF">
				<span class="RewardCard__PledgeAmount-sc-11jni8b-6 cMOTuF">
				${giftCard.buyAmount}명이 선택
            	</span>
			</div>
			<div class="doSKXg">
				<fmt:formatNumber value="${giftCard.gift_min}" pattern="#,###"/>  원 +
				<div class="ihPVAR">${giftCard.gift_desc} </div>
			</div>
			<ul class="RewardCard__Items-sc-11jni8b-14 ivsvtS"
				<c:if test="${status.first}"> style="display: none;" </c:if>>
				<c:forEach var="item" items="${giftCard.items}">
						<li class="kYvoWT">&lt;${item.item_name}&gt;&nbsp;<span>
                              ( x ${item.item_cnt})</span></li>
				</c:forEach>				
			</ul>
			<div class="RewardCard__DeliveryDate-sc-11jni8b-16 gRjZWy"
				<c:if test="${status.first}"> style="display: none;" </c:if>>
					<span>예상 전달일 &nbsp;<b>2023년 10월 25일</b></span>
			</div>
			<div class="ExtraPledge__Wrapper-sc-6m3rsu-0 ipAlaK">
				<div>추가 후원금(선택)</div>
				<div class="ciHGYP"><p class="fduvas"></p></div>
			</div>
			<div>*더 후원해주시면 프로젝트 성사가 앞당겨집니다.</div>
			<div class="ExtraPledge__ButtonWrapper-sc-6m3rsu-2 xWAlK">
				<button class="fnt-p2" color="gray10">+ 5천 원</button>
				<button class="fnt-p2" color="gray10">+ 1만 원</button>
				<button class="fnt-p2" color="gray10">+ 5만 원</button>
				<button class="fnt-p2" color="gray10">+ 10만 원</button>
			</div>
			<button class="fnt-p1" color="main80">
				<a id="deliverLink" href="/tumblbug/pay.do?pro_cd=${pro_cd}&gift_cd=${giftCard.gift.gift_cd}">															<span>${giftCard.gift_min}원 후원하기</span>
				</a>
			</button>
		</section>
	</c:forEach>
</div>
```

</br>

</div>
</details>

### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">

<br>

<img width="800" alt="상세보기" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/63423e4c-dd32-4034-b716-04453e48f9d0">


</div>
</details> 


<hr>


### ✔️ 대표 이미지 슬라이드  

* c:forEach 문으로 서버에서 전달받은 프로젝트의 대표이미지를 반복문으로 출력 후 display 속성을 none 줌 

* showSlide(index)로 매개변수 index에 따라 화면에 해당 이미지를 보여준다. 

* prev, next 버튼(<, >)과 이미지 하단의 page 불릿 (○ ○ ○ ○ ○ )으로 사용자 동작에 따라 보여줄 이미지 index를 바꿔 슬라이드를 넘긴다. 

  

### 💻 code

<details>
<summary>view.jsp</summary>
<div markdown="1">


 ```jsp
<script>
var size = ${imageFiles}.size()
showSlides(0);
								
function showSlides(slideIndex) { 
		// 모두 초기화 하는 함수 
		$(".swiper-wrapper .swiper-slide").css("display", "none");
		// 전체 감싸고 있는 div 태그 
		$(".swiper-pagination-bullets span.swiper-pagination-bullet").removeClass("swiper-pagination-bullet-active"); 
									
		// 0번째 슬라이드만 나타나게끔 
		$(".swiper-wrapper .swiper-slide")
				.eq(slideIndex)
				.css("display", "block"); 
		$(".swiper-pagination-bullets span.swiper-pagination-bullet")
				.eq(slideIndex)
				.addClass("swiper-pagination-bullet-active");
		} // showSlides
								
// <> 
function changeSlide(value) { // prev를 누르면 -1이, next를 누르면 1이 넘어감 
		slideIndex += value; 
		var size = <%= ((ArrayList)request.getAttribute("imageFiles")).size()%>
		
        if(slideIndex == size+1) slideIndex=0;
		else if(slideIndex == -1) slideIndex=2;
									
		showSlides(slideIndex);
	}
									
// ooo 
function dotSlide(value) {
	slideIndex = value; 
	showSlides(slideIndex);
								}								
</script>
 ```



</div>
</details>

### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">

<br>
<img width="282" alt="이미지 슬라이드" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/286503ac-9d0e-4020-af29-041d1948eea3">
</div>
</details>

<hr>

### ✔️ 네비게이션 바 

* 프로젝트 설명의 각 파트별 버튼(소개, 예산, 일정 등) 을 누르면 해당 내용이 있는 곳으로 스크롤을 이동
* 이 네비게이션 바는 스크롤 위치에 상관없이 화면 상단에 고정
* 클릭된 버튼엔 active 클래스를 활용해 css 효과 적용 

### 💻 code

<details>
<summary>view.jsp</summary>
<div markdown="1">


 ```jsp
<script>
var caYfnf = $(".caYfnf").offset().top;
									
$(window).scroll(function() {
		var window = $(this).scrollTop();
									  
		if(caYfnf <= window) {
			$(".cgJIkg").addClass("fixed");
		}else{
			$(".cgJIkg").removeClass("fixed");
		}
	})
									
document.addEventListener("DOMContentLoaded", function() {
		var links = document.querySelectorAll(".style__SectionTabs-qkz7cf-5 a");
									
		links.forEach(function(link) {
			link.addEventListener("click", function(event) {
			event.preventDefault(); // 링크 클릭 시 기본 동작을 막습니다.
									
	 // 현재 엑티브 클래스를 가진 요소가 있으면 제거합니다.
		var activeLink = document.querySelector(".style__SectionTabs-qkz7cf-5 a.isActive");
									      
        if (activeLink) {
				 activeLink.classList.remove("isActive");
		}
									
	// 현재 엑티브 클래스를 가진 요소에 엑티브 클래스를 추가합니다.
		link.classList.add("isActive");
									
		var linkText = link.textContent.trim(); // 클릭된 링크의 텍스트를 가져와 공백을 제거한 후 사용합니다.
		var targetDivId ; 
		
                if (linkText === "소개") {
					targetDivId = "purpose" ;
				} else if (linkText === "예산") {
					targetDivId = "budget";
				} else if (linkText=== "일정") {
					targetDivId = "schedule";
				} else if (linkText=== "팀 소개") {
					targetDivId = "introduction";
				} else if (linkText=== "선물 설명") {
					targetDivId = "rewardsDescription";
				} else if (linkText=== "신뢰와 안전") {
					targetDivId = "refundExchangePolicy";
				} // if 
									      
		var targetDiv = document.getElementById(targetDivId);
									      
        // 스크롤 이동
		if (targetDiv) {
			var targetDivOffset = targetDiv.offsetTop;
			window.scrollTo({ top: targetDivOffset, behavior: "instant" });
				 }
			});
		 });
	});
							

// 상단에 고정 
			var contentsNavigation = $("#contentsNavigation").offset().top;
			
			$(window).scroll(function() {
				  var window = $(this).scrollTop();
				  
				  if(contentsNavigation <= window) {
				    $("#contentsNavigation").addClass("fixed");
				  }else{
				    $("#contentsNavigation").removeClass("fixed");
				  }
			})
</script>
 ```



</div>
</details>

### 📷 View

<details>
<summary>Image</summary>
<div markdown="1">

<br>
<img width="400" alt="네비게이션바11" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/949ddfc4-2e4b-405a-b29a-f58b6e4ba539">
<img width="500" alt="네비게이션바2" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/b2b6ef6b-0bcd-473f-8148-453bed9f5119">


</div>
</details>


<hr>


### ✔️ 선물 선택

* 목록으로 출력되는 각 선물 카드는 두개의 섹션으로 나뉨 
* section 1 : 선물 및 아이템 정보 / section 2: 추가 후원금 입력란 및 후원버튼 
* section 1 클릭시 section 2로 슬라이드 전환 
* 옵션이 있는 아이템은 토글 드롭다운으로 출력하며 반드시 선택받는다. 
* 추가 후원금은 버튼 또는 텍스트 작성으로 입력하며 해당 추가 후원금은 즉각적으로 결제금액에 반영됨


### 💻 code

<details>
<summary>view.jsp</summary>
<div markdown="1">


 ```jsp
<button class="SolidButton__Button-sc-1gsinzz-0 llVOtQ Rewards__StyledSelectRewardDetailButton-kxhggz-6 etABXh fnt-p1" color="main80">
	<a id="deliverLink" href="/tumblbug/pay.do?pro_cd=${pro_cd}&gift_cd=${giftCard.gift.gift_cd}">												<span>${giftCard.gift_min}원 후원하기</span>
	</a>
</button>

<script type="text/javascript">
$(function() {
	$(".fjuLVq").on("click", function() {
			$(this).find(".ehQhai").addClass("iVhtJj"); // 두번째 섹션 묶음 추가 
			$(this).find(".ehQhai").removeClass("ehQhai"); // 기존 섹션 삭제(안보이게)
						
			$(this).find(".gcTNai").addClass("ehQhai"); // 두번째 섹션 묶음 추가 
			$(this).find(".gcTNai").removeClass("gcTNai");// 기존 섹션 삭제(안보이게)
						
			$(this).find(".fjuLVq").removeClass("cfXECD"); // 기존 섹션 삭제(안보이게)
			$(this).find(".fjuLVq").addClass("eyDSsV"); // 두번째 섹션 묶음 추가 
						
			var secHeight = $(this).find(".ehQhai").height();
			$(this).find(".bzcMYO").css("height", secHeight);
		});
						
// 1) 5000원, 10000원 클릭하면  
	$(".xWAlK button").on(
		"click",
		function() {
				$(".bfmNPl").val(
					Number($(".bfmNPl").val())+ Number($(this).data('money')));
				$('.wmJOZ button').show();
				$(".fnt-p1 span").html($(".bfmNPl").val() + "원 후원하기");
		});
						
	$(".wmJOZ button").hide();
						
// 2) 텍스트박스에 가격 입력하면 
	$('.bfmNPl').on('input', function() {
		var inputValue = $(this).val();
		var numericValue = inputValue.replace(/\D/g, '');
							
// 그 입력값 원래 적혀있던 총 예정금액 가격에 더함 
	$(this).val(numericValue);
	$(".fnt-p1 span").html(inputValue + "원 후원하기");
							
// x버튼 보이고 사라지고
	if ($(this).val().trim() !== '') {
		$('.wmJOZ button').show();
	} else {
		$('.wmJOZ button').hide();
	}
});
// x 버튼 클릭 
	$('.wmJOZ button').on('click', function() {
		$('.bfmNPl').val('');
		$(".fnt-p1 span").html("원 후원하기");
		$(this).hide();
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

<img width="250" alt="선물선택1" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/20391fcf-f58a-4800-8f28-9c8b210482a1">
<img width="280" alt="선물선택2" src="https://github.com/Vida0822/Tumblbug_JSP_Project/assets/132312673/e12265b9-e396-455e-a88a-aa2f266f06f4">
</div>
</details>

<hr>

