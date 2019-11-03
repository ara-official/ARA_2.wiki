# ARA_2 front-end directory refac
## old directory
<pre>
src
+-client
| --Root.js // 시작 지점. Route, store, App 을 call 한다.
+-components
| +-filter // "/MapAndList" 상단 filter button 에 해당한다. (동작 미구현)
| | --FilterDate.js
| | --FilterEtc.js
| | --FilterPeople.js
| +-login // "/" 우측 상단 로그인 버튼 내용에 해당한다. (동작 미구현)
|   --LoginFacebook.js
|   --LoginGoogle.js
| --Content.js // MapAndList 에 뿌려줄 하나의 content
| --ContentForm.js // NOT USED
| --ContentList.js // Content 의 모음이다.
| --index.js // index.js 가 필요한가?
+-containers // store 와 각 page? 를 연결하기 위해 사용한다.
| --ContentContainer.js
| --CreateContentContainer.js
| --MapAndListContainer.js
| --PageContentContainer.js
| --StartContainer.js
+-css (생략)
+-img (생략)
+-pages // USER 입장에서 접근 가능한 개개의 page 를 나타낸다.
| --CreateContent.js
| --Home.js
| --index.js
| --MapAndList.js
| --PageContent.js
| --PageLogin.js
| --PageProfile.js
| --Start.js
+-shared
| --App.js // Route 를 설정? 하기 위해 사용한다. URL 과 각 page 를 mapping 한다.
+-store // 각 page 의 data 를 관리하기 위해 사용한다.
| +-modules // 기능 단위로 data 를 구분한다.
| | --content.js
| | --counter.js
| | --index.js
| | --search.js
| | --userinfo.js
| --configuer.js // for configuration
| --index.js // ?
--App.css
--App.test.js
--index.css
--index.js // ?
--serviceWorker.js
</pre>

## new directory