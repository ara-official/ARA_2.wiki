# ARA_2 front-end directory refac
## old directory
<pre><code>
src
+-client
| --Root.js // 시작 지점. Router, store, App 을 call 한다.
+-components
| +-filter // "/MapAndList" 상단 filter button 에 해당한다.
| | --FilterDate.js
| | --FilterEtc.js
| | --FilterPeople.js
| +-login // "/" 우측 상단 로그인 버튼 내용에 해당한다.
|   --LoginFacebook.js
|   --LoginGoogle.js
| --Content.js
| --ContentForm.js
| --ContentList.js
| --index.js
+-containers
| --ContentContainer.js
| --CreateContentContainer.js
| --MapAndListContainer.js
| --PageContentContainer.js
| --StartContainer.js
+-css (생략)
+-img (생략)
+-pages
| --CreateContent.js
| --Home.js
| --index.js
| --MapAndList.js
| --PageContent.js
| --PageLogin.js
| --PageProfile.js
| --Start.js
+-shared
| --App.js
+-store
| +-modules
| | --content.js
| | --counter.js
| | --index.js
| | --search.js
| | --userinfo.js
| --configuer.js
| --index.js
--App.css
--App.test.js
--index.css
--index.js
--serviceWorker.js
</code></pre>

## new directory