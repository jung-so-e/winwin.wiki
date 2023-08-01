# 📌Join

### ✔️회원가입

- 모달창 여러개를 활용해 마지막 버튼을 눌렀을 때 회원가입이 완료됨
- SMS API를 이용해 회원의 번호로 인증 번호를 전송하고, 회원이 입력한 번호와 인증 번호가 일치하면 다음으로 넘어감
- 관심 태그 최소 1개에서 최대 3개까지 생성/삭제 할 수 있음
- 첨부파일 올리기/삭제하기
- 유효성 검사를 통해 데이터의 중복 또는 잘못된 형식을 막음


#### 🖥️ code
<details>
<summary>UserRestController.java</summary>
<div markdown="1">

```java

@Controller
@RequiredArgsConstructor
@RequestMapping("/main/*")
public class MainController {

    private final UserService userService;
    private final StudyService studyService;
    

    @PostMapping("/main")
    public RedirectView header(UserDto userDto, @RequestParam("subNumber") List<Integer> subNumbers,  Integer certificationNumber){
        userService.userRegister(userDto);

        CategoryBridgeVo categoryBridgeVo = new CategoryBridgeVo();
        categoryBridgeVo.setUserNumber(userDto.getUserNumber());


        for(int i : subNumbers){
            categoryBridgeVo.setSubNumber(i);
            userService.categoryBridge(categoryBridgeVo);
        }


        if(userDto.getUserPosition().equals("mentor")){
            MentorDto mentorDto = new MentorDto();
            mentorDto.setUserNumber(userDto.getUserNumber());
            mentorDto.setCertificationNumber(certificationNumber.intValue());

            userService.joinMentor(mentorDto);
        }
        
        return new RedirectView("/main/main");
    }

```

</div>
</details>

<details>
<summary>UserService.java</summary>
<div markdown="1">

```java

//    회원 등록
    public void userRegister(UserDto userDto){
        if(userDto == null){ throw new IllegalArgumentException("회원 정보 xxxxxxxxxxxxxx");}
        userMapper.join(userDto);
    }
//    아이디 중복 검사
    public int checkId(String userId){
        if(userId == null){
            throw new IllegalArgumentException("아이디가 없습니다.");
        }
        return userMapper.checkId(userId);
    }

    //    닉네임 중복 검사
    public int checkNickname(String userNickname){
        if(userNickname == null){
            throw new IllegalArgumentException("닉네임 없음");
        }
        return userMapper.checkNickname(userNickname);
    }

    // 관심분야 카테고리
    public List<CategoryVo> findCategoryJ(){
        List<CategoryVo> categoryJ = userMapper.categoryJ();

        for (int i=0; i<categoryJ.size(); i++){
            categoryJ.get(i).getMainCode();
            categoryJ.get(i).getMainName();
        }

        return categoryJ;
    }

    public List<CategoryVo> findCategoryH(){
        List<CategoryVo> categoryH = userMapper.categoryH();

        for (int i=0; i<categoryH.size(); i++){
            categoryH.get(i).getSubNumber();
            categoryH.get(i).getSubName();
        }

        return categoryH;
    }

    public List<CategoryVo> findSubCategory(String maindCode){
        List<CategoryVo> subCategory = userMapper.subCategory(maindCode);
        return subCategory;
    }

    public void categoryBridge(CategoryBridgeVo categoryBridgeVo){
        if(categoryBridgeVo == null){throw new IllegalArgumentException("존재하지 않는 카테고리 번호");};
        userMapper.categoryBridge(categoryBridgeVo);

    }

    public void joinMentor(MentorDto mentorDto){
        if(mentorDto == null){throw new IllegalArgumentException("존재하지 않는 회원");};
        userMapper.joinMentor(mentorDto);
    }

    public void joinPfp(UserPfpDto userPfpDto){
        userMapper.joinPfp(userPfpDto);
    }

    // 인증 태그 카테고리
    public List<UserCategoryVo> certificationH(){
        List<UserCategoryVo> categoryH = userMapper.certificationH();

        for (int i=0; i<categoryH.size(); i++){
            categoryH.get(i).getMainCode();
            categoryH.get(i).getMainName();
        }

        return categoryH;
    }

    public List<UserCategoryVo> certificationJ(){
        List<UserCategoryVo> categoryJ = userMapper.certificationJ();

        for(int i=0; i<categoryJ.size(); i++){
            categoryJ.get(i).getSubNumber();
            categoryJ.get(i).getSubName();
        }

        return categoryJ;
    }

    public List<UserCategoryVo> certificationSub(String mainCode){
        List<UserCategoryVo> subCategory = userMapper.certificationSub(mainCode);
        System.out.println(subCategory);
        return subCategory;
    }

```

</div>
</details>

<details>
<summary>UserMapper.xml</summary>
<div markdown="1">

```sql

    <!--회원가입-->
    <insert id="join">
        <selectKey keyProperty="userNumber" order="BEFORE" resultType="Long">
            SELECT SEQ_WWUSER.NEXTVAL FROM DUAL
        </selectKey>
        INSERT INTO WW_USER (USER_NUMBER, USER_NAME, USER_ID, USER_PASSWORD, USER_EMAIL, USER_RRNUMBER, USER_NICKNAME,
        USER_PHONE_NUMBER, USER_BELONG, USER_GENDER, USER_IDENTITY, USER_POSITION)
        VALUES (#{userNumber}, #{userName}, #{userId}, #{userPassword}, #{userEmail}, #{userRrnumber}, #{userNickname},
        #{userPhoneNumber}, #{userBelong},
        <trim suffix=",">
            <if test="userGender == 1 or userGender == 3">
                '남'
            </if>
            <if test="userGender == 2 or userGender == 4">
                '여'
            </if>
        </trim>
        <trim suffix=",">
            <if test="userIdentity.equals('identity-worker')">
                '직장인'
            </if>
            <if test="userIdentity.equals('identity-un-student')">
                '대학생'
            </if>
            <if test="userIdentity.equals('identity-high-student')">
                '고등학생'
            </if>
        </trim>
        <trim suffix=")">
            <if test="userPosition.equals('mentor')">
                '멘토'
            </if>
            <if test="userPosition.equals('mentee')">
                '멘티'
            </if>
        </trim>
    </insert>

    <!--회원번호로 이름, 윙 갯수, 상태 조회-->
    <select id="findUserInfo" resultType="userDto">
        SELECT USER_NICKNAME, USER_WING, USER_STATUS , USER_POSITION
        FROM WW_USER
        WHERE USER_NUMBER = #{userNumber}
    </select>

    <!-- 아이디 중복 체크 -->
    <select id="checkId" resultType="_int">
        SELECT COUNT (*)
        FROM WW_USER
        WHERE USER_ID = #{userId}
    </select>

    <!-- 닉네임 중복 체크 -->
    <select id="checkNickname" resultType="_int">
        SELECT COUNT (*)
        FROM WW_USER
        WHERE USER_NICKNAME = #{userNickname}
    </select>
    
    <!-- 관심분야 카테고리 -->
    <select id="categoryH" resultType="categoryVo">
        SELECT *
        FROM MAIN_CATEGORY mc
        WHERE MAIN_CODE LIKE '1__'
    </select>

    <select id="categoryJ" resultType="categoryVo">
        SELECT *
        FROM MAIN_CATEGORY mc
        WHERE MAIN_CODE LIKE '2__'
    </select>

    <select id="subCategory" resultType="categoryVo">
        SELECT *
        FROM SUB_CATEGORY sc
        WHERE main_code = #{mainCode}
    </select>

    <!-- 관심분야 태그 bridge -->
    <insert id="categoryBridge">
        <selectKey keyProperty="bridgeNumber" order="BEFORE" resultType="Long">
            SELECT SEQ_BRIDGE.NEXTVAL FROM DUAL
        </selectKey>
        INSERT INTO SU_BRIDGE (BRIDGE_NUMBER, SUB_NUMBER, USER_NUMBER)
        VALUES (#{bridgeNumber}, #{subNumber}, #{userNumber})
    </insert>

    <!-- 회원가입 시 멘토테이블 등록 -->
    <insert id="joinMentor">
        <selectKey keyProperty="mentorNumber" order="BEFORE" resultType="Long">
            SELECT SEQ_MENTOR.NEXTVAL FROM DUAL
        </selectKey>
        INSERT INTO MENTOR (MENTOR_NUMBER, USER_NUMBER, SUB_NUMBER)
        VALUES (#{mentorNumber}, #{userNumber}, #{certificationNumber})
    </insert>

    <!-- 인증 태그 -->
    <select id="certificationH" resultType="userCategoryVo">
        SELECT *
        FROM MAIN_CATEGORY
        WHERE MAIN_CODE LIKE '1__'
    </select>

```

</div>
</details>

#### 📸 view
<details>
<summary>Image</summary>
<div markdown="1">

<img src="https://github.com/jung-so-e/winwin/assets/126244834/7409fbbc-f5c9-41b5-8b24-d922249b1944" width="300px" />
<br/>
<img src="https://github.com/jung-so-e/winwin/assets/126244834/663156f4-9a40-4592-a088-7c4ef5edadaa" width="300px" />
<br/>
<img src="https://github.com/jung-so-e/winwin/assets/126244834/da9495b3-0b29-42cd-a722-921a9fd09178" width="300px" />
<br/>
<img src="https://github.com/jung-so-e/winwin/assets/126244834/bc513c3d-d23f-4303-8c73-21f1cc6381ef" width="300px" />
<br/>
<img src="https://github.com/jung-so-e/winwin/assets/126244834/26acc3cb-4ed5-4187-80a6-d76e5e8bb80b" width="300px" />
// 멘티로 가입시 여기서 회원가입 완료 <br/>
<img src="https://github.com/jung-so-e/winwin/assets/126244834/48aa4012-751b-47ac-9c74-d7c4027d600a" width="300px" />
<br/>
<img src="https://github.com/jung-so-e/winwin/assets/126244834/0c19346e-e89a-423c-a72a-bbc217e76c8d" width="300px" />
<br/>
<img src="https://github.com/jung-so-e/winwin/assets/126244834/0f8b6195-a271-4a09-bd2a-e277baacd2d6" width="300px" />
<br/>
<img src="https://github.com/jung-so-e/winwin/assets/126244834/4221ba51-4295-44cf-9764-525df390aaa1" width="300px" />


</div>
</details>

<details>
<summary>JoinGip</summary>
<div markdown="1">


<img src="https://github.com/jung-so-e/winwin/assets/126244834/8c0d778e-6d11-422a-aca3-7438d19ae95b" width="500px"/>
<img src="https://github.com/jung-so-e/winwin/assets/126244834/6b1f620a-b867-4dcf-98d0-684529feed5b" width="500px"/>

</div>
</details>



***



