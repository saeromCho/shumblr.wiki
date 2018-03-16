Welcome to the ****shumblr**** wiki!

https://github.com/saeromCho/shumblr/issues/1
npm 프로젝트를 만들어요 #1

******************************************************************************************************************

npm : node package manager.
- 가장 핵심은 누군가가 짜놓은 코드를 가져다가 쓸 수 있다는 것. 
- 내가 작성한 코드도 배포하면 다른 사람이 가져다가 쓸 수 있다는 것. => reusable-code(, packages or modules) 라고 하더라.
- 공유에 의한 편리.
- 사용되는 세부적인 기술스펙들을 모아다가 꾸려놓은 패키지.
- npm의 내부내용을 작성한 사람이 관련된 기술스펙들의 버전을 업데이트하면, 이 npm을 사용하는 dependent한 사람들은 npm update( or install)을 하기만 한다면 기술스펙 버전을 쉽게 update 할 수 있음.
* (Q) 근데 npm update는 이를 작성한 사람에게만 권한이 있겠죠?
* (Q) 웹사이트는 수많은 package들로 이루어져 있는데, 그럼 엄청나게 많은 package.json파일들을 갖고 있는건가..? 그렇겠지?
- 즉, 우리가 shumblr에서 사용될 기술스펙들이 모아져있는 npm을 작성한 뒤 게시하면, 다른 사람들은 이 npm을 다운받음으로서 쉽게 shumblr에서 사용되는 기술스택의 세팅을 끝낼 수 있다!

---
## Comment
npm과 package (혹은 모듈), 두가지의 개념을 명확히 구분해서 다시 적어 주세요. 두개를 구분해서 정리하다보면 위의 질문들이 좀 해결될 수 있을 것 같습니다.

---
## _comment by rom_

[npm과 package(혹은 모듈)의 차이점]

package(혹은 모듈) 보다는 npm이 더 큰 개념.
node.js에서 사용하는 package(또는 모듈)들을 패키지로 만들어서, npm을 통해 통합관리하고 배포할 수 있는... 어떤 여러 package(모듈)들을 컨트롤해주는 관리자라고 볼 수 있겠다.

******************************************************************************************************************

- 이 packages(npm)는 package.json 이라는 파일을 데리고 다닌다. package.json은 package들의 metadata들이 들어있는 파일.
- 필요로하는 package들은 npm 웹사이트에서 찾을 수 있다
- Node Package Manager로 npm을 시작할 수 있다.
* (Q) 사실 Node Package manager가 npm인데, 이걸로 npm을 시작할 수 있다는 게 잘 이해가 가지 않는군요..
---
## Comment
저 문장은 정확히 해석된 문장이 아닙니다. npm은 (처음에) node package manager로 출발했다, 는 뜻입니다. 
좀 더 자세히 설명을 덧붙이면, npm은 처음엔 node package manager의 줄임말로 시작했지만, 이제는 더이상 그렇지 않다고 우기는 중입니다.
그냥 npm은 npm일 뿐이라고 하더라고요.
근데 사실 맞는 이야기인게, 우리는 drfts에서 npm을 쓰지만, 우리는 노드 패키지를 만들고 있지는 않으니까요.
npm은 정확히 말하면, JavaScript 기반의 프로젝트를 위한 패키지 매니저입니다.
******************************************************************************************************************

- they use the npm cilent which is installed on their computer to publish that code up to the registry. => 그들은 레지스트리에 그 코드를 게시하기 위해 그들의 컴퓨터에 설치된 npm cilent를 사용합니다.
* (Q) 여기서 registry는 어떤 기록지인가요? package.json을 의미할까요?  => The registry is a large database of information about packages. => ‘패키지와 관련된 정보, 리스트들이 기록된 곳’ 인가보다
---
## Comment
npm은 자체적으로 중앙 저장소(registry)를 가지고 있습니다. https://www.npmjs.com/ 에 들어가시면 모든 패키지를 검색할 수 있습니다. 그 검색은 패키지들이 레지스트리에 등록되어 있기 때문에 가능합니다.
******************************************************************************************************************

- npm를 이루는 요소에는 세가지가 있다고 하는데, 이게 진짜 npm을 구성하는 요소인지는 잘 모르겠다.
- 하나는 website : npm패키지를 찾을 수 있는 중요한 공간, npm과 관련된 중요한 정보들을 얻을 수 있는 공간. npm을 이용하는데 있어서 중요한 요소이지 구성하는 요소는 아닌 거 같지만, npm을 다운받을 수 있는 곳이라는 점에서는... 요소일 수도 있겠다.
- 두번째, registry : npm이 곧 module’s’(or package’s’)라고도 볼 수 있을 거 같은데, ‘npm을 구성하는 여러 기술스펙의 package들이 기록되어 있는 공간.’ 이라고 보면 될 거 같다.
- 세번째, CLI(Command Line Interface) : npm을 실행시킬 수 있는 공간(maybe, npm use only in terminal..?).
---
## Comment
위에도 말했지만, npm과 module을 정확히 구분해서 이해해 주세요.
세번째는, npm을 쉘에서 실행 가능하다는 의미입니다.
******************************************************************************************************************

- once there's an entry for this packages in the registry then other developers can use their clients to install the package from the registry. => 레지스트리에 이 패키지에 대한 항목이 있으면 다른 개발자가 해당 클라이언트를 사용하여 레지스트리에서 패키지를 설치할 수 있습니다.
* (Q) npm client는 뭐지, client를 사용한다는 게 무슨 말인지 잘 모르겠네요. => npm을 install할 사람이 사용하는 local터미널일까요?

* (Q) Node modules는 뭐죠
---
## Comment
"npm client"라는 말은 없는데.. npm의 registry는 서버의 개념이고, 우리 모두는 그 중앙 저장소에 기생하고 있는 클라이언트입니다.
Node modules가 무엇인지는 새롬님이 알아봐주세요. 대단한 건 아닙니다.
******************************************************************************************************************

expertise - 전문지식
dedicate - 전념하다, 헌신하다
code up - 기록하다
publish - 게시하다
entry - 항목
Adapt - 맞추다, 적응하다, 조정하다
incorporate - 포함하다
