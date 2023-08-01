# 📌Main

### ✔️메인 페이지

- 로그인 했을 시 헤더에 해당 회원 닉네임과 남은 윙포인트가 띄워짐
- <모임> 게시판에 있는 글들이 좋아요(인기)순으로 정렬됨 - 슬라이드

#### 🖥️ code
<details>
<summary>MainController.java</summary>
<div markdown="1">

```java

@Controller
@RequiredArgsConstructor
@RequestMapping("/main/*")
public class MainController {

    private final UserService userService;
    private final StudyService studyService;


    /* 프로젝트 인기순(좋아요)으로 조회*/
    @GetMapping("/main")
    public String meetingHomeForm(Model model){
        List<StudyVo> projectList = studyService.findMainList(1);
        List<StudyVo> studyList = studyService.findMainList(2);
        System.out.println(projectList);
        model.addAttribute("projectList", projectList);
        model.addAttribute("studyList", studyList);

        return "main/main";
    }
}
```

</div>
</details>

<details>
<summary>UserService.java</summary>
<div markdown="1">

```java

    //  회원 일부 정보 가져오기
    public UserDto findUserInfo(Long userNumber){
        if(userNumber == null){throw new IllegalArgumentException("회원 번호 누락");};

        return Optional.ofNullable(userMapper.findUserInfo(userNumber))
                .orElseThrow(()->{throw new IllegalArgumentException("존재하지 않는 회원");});
    }
```

</div>
</details>

<details>
<summary>UserMapper.xml</summary>
<div markdown="1">

```sql
    
    <!--회원번호로 닉네임, 윙 갯수, 상태 조회-->
    <select id="findUserInfo" resultType="userDto">
        SELECT USER_NICKNAME, USER_WING, USER_STATUS , USER_POSITION
        FROM WW_USER
        WHERE USER_NUMBER = #{userNumber}
    </select>
```

</div>
</details>

#### 📸 view
<details>
<summary>MainImage</summary>
<div markdown="1">
<br>

**메인페이지 (전체)** <br>
<img src="https://github.com/jung-so-e/winwin/assets/126244834/e8f45062-cc2f-4786-880a-013a7e3bc1e8"/>  

</div>
</details>

<details>
<summary>HeaderImage</summary>
<div markdown="1">
<br>

**메인페이지 (헤더-로그인 전)** <br>
<img src="https://github.com/jung-so-e/winwin/assets/126244834/4405e16a-a2c3-45a4-b9f1-77f8cf2c1687"/>  

**메인페이지 (헤더-로그인 후)** <br>
<img src="https://github.com/jung-so-e/winwin/assets/126244834/3a2b4722-3c85-4298-843d-b5636b406648"/> 

</div>
</details>

<details>
<summary>SlideGip</summary>
<div markdown="1">
<br>

**메인페이지 (슬라이드)** <br>
![ezgif-5-9c07e5ca0e](https://github.com/jung-so-e/winwin/assets/126244834/0255352d-ed2c-440c-bef1-aa74512e9124)

</div>
</details>

***

