# 📌 Login

### ✔️ 로그인 

* 로그인 시 Ajax를 사용하여 비동기 방식으로 DB에 저장된 ID와 PW를 가져와
  사용자가 입력한 값과 비교해서 값이 일치할 때 로그인 허용   
* 아이디 저장 체크 박스를 체크하고 로그인 시 30분 동안 저장하는 Cookie 생성
* 로그인 성공 시 Session 생성 및 메인 페이지로 이동
  </br></br>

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

<details>
<summary>Image</summary>
<div markdown="1">
</div>
</details> 



# 📌 MyPage(회원 정보 수정)

### ✔️ MyPage(회원 정보 수정)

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