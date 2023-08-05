# 📌 상세 페이지

### ✔️ 프로젝트 상세보기 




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

<hr>


### ✔️ 선물 선택

* 이 네비게이션 바는 스크롤 위치에 상관없이 화면 상단에 고정
* 클릭된 버튼엔 active 클래스를 활용해 css 효과 적용 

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

<hr>

