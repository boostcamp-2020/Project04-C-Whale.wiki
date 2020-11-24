<details>
    <summary>2020-11-23</summary>

사당역 투썸 3시에 모임(Web)

* 오늘에 해당하는 project/today API 만들기
  * get API는 일정한 데이터를 가져와야 하는데 get이 맞는가? 

* uuid에 대한 논의
  * 보안은 좋지만 삽입하는데 드는 비용은 ? 

* FE, BE를 병행해야 할듯

* Sequlieze Mock 으로 Test 환경 세팅 성공!
 => 기술 공유 합시다

* iOS 드디어 본격 개발에 들어가다. 🔥
  * diffable 만만치 않다.. custom 지옥에 빠져 허우적..

</details>

<details>
    <summary>2020-11-24</summary>

--------------------------
**Vue js CSS Library 선택**

* Bootstrap-Vue : 반응형 웹 만들 때 좋다. 
* Vue Material : 구글에서 만듬. 깔끔
* **Vuetify :** Material Design 기반 
* Quasar : Material Design, IOS 테마 둘다 지원 . 

=> Vuetify, Quasar 둘 중에 하나 생각. Quasar는 조금 어려워보이고 오버스펙같으므로 일단 Vuetify



**async wrapper** 

* 코드 작성에는 편하나 가독성으로 쓰지 않는 것으로!



**에러 핸들링**

* 지금껏 sequelize error는 try catch로 response에 바로 담아줬는데, 발생 예상되는 에러들을 ``throw``로 처리해주는 방식을 새로 알았다.

* 나머지 에러는 다 next 로 넘겨줘서 500 (Internal Server error)로 처리.



**TDD**

장점

* 테스트케이스를 짜면서 다양한 케이스들을 생각해볼 수 있는 것은 좋은 것 같다.
* 기분이 좋다. 모든 케이스를 커버한 기분
* postman으로 일일이 실행해주지 않아도 된다.

단점

* mock DB를 쓰려고 했으나 문서가 부족하고 다뤄줘야 할 변수들이 너무 많아서 포기..
   * sequelize-mock은 faceInstance를 만들어서, 실제 sequelize method를 사용할 수 있지만, 저장되지는 않는다.
   * 따라서, 모든 테스트마다 결과를 반환해줄 queueResult에 저장해줘야 하는데, 앞으로 개발할 api들에 쓰이는 instance마다 생성할 수 없다고 판단함
* 세팅에 시간이 많이 걸린다.
* 단순히 received와 expect를 비교해주기 때문에 에러가 났을 때 어떤 에러인지 바로 알기 어렵다. 결국 ``console.log``로 에러를 찍어서 봐야 한다는 불편함.


**[Compositonal Customizing](https://www.notion.so/woongss/D-f1d2563621db4baaaf820c61ceeb28d5#bdee76f9cde74886bd6f10d2f1706b56)**

**Editing Mode**
- 뷰컨에 setEditing 이라는 게 있다는 걸 알았다. 이걸로 edit 모드를 일괄적으로 처리할 수 있어 좋다 

### 오늘의 한마디


> 파인애플
```
현재시각 00시 18분, 오늘은 깃을 잘못 만져서 코드를 한번 날려먹었다 ㅎ  
좋은 게 좋은 거라고 초반에 경험해서 다행이다. 다음주쯤에 이랬으면 멘탈 심하게 나갔을듯 ㅎ  
오늘은 수정까지 폭풍 개발했다!! 뷰컨에 setEditing이라는 게 있다는 걸 처음 알았다. 디퍼블하고도 많이 친해지고, 많이 배워가는 하루
```

> 커널
```
오늘은 Collectionview Compositional layout 개발을 계속 했다. 형태가 정말 다양하지만 자료가 부족해 맞게 쓰는건지 잘 모르겠지만 그래도 이젠 조금 익숙해지긴 했다!
자야하는데 개발했더니 머리가 깨어있다.. 근데 추가개발은 하기 싫고 내일 강남가야되니까 자야하는데...ㅠㅠ 
유튜브나 좀 봐야겠다.. 영상추천으로 swift추천 안해줬으면..
```

> 토니
```
아침에 너무 달렸더니 낮에 졸도했다. 
sequelize mock이랑 이틀 내내 싸우다가 결국 놓아주게 되었다. 쓸모없는 것 ^^
TDD로 개발을 하니 그래도 색다른 느낌이다. Vue도 테스트코드를 짜고 싶다..
```

</details>