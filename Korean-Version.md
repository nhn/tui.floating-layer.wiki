## FloatingLayer v1.0.0

**플로팅 레이어**는 모달창, 컨텍스트 메뉴와 같이 페이지상에 `absolute` 속성을 갖는 앨리먼트들을 띄우기 위한 투명한 레이어 입니다.  
플로팅 레이어 컴포넌트는 다른 컴포넌트와 함께 사용할 수 있고 옵션을 설정해 모달창의 배경색, 사이즈를 커스터마이징 할 수도 있습니다.  

이제 플로팅 레이어를 이용해 여러 컴포넌트들을 띄워보세요!

### 플로팅 레이어로 모달창 생성하기

**[Step 1]** 다음 2개의 스크립트 파일을 아래 순서대로 페이지에 포함시킵니다. (페이지 하단 추가 권장)
```js
....
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="component-floatinglayer.js"></script>
....
```

**[Step 2]** 플로팅 레이어를 생성합니다.
```html
<!-- 플로팅 레이어 태그 -->
<div id="fl"></div>
```
```js
// 배경이 투명한 모달창을 생성하는 경우
var layer = new tui.component.FloatingLayer(document.getElementById('fl'));
```
```js
// dimm 처리 모달창을 생성하는 경우
var layer = new tui.component.FloatingLayer(document.getElementById('fl'), {modaless: true});
```

**[Step 3]** 모달창 컨텐츠를 생성하고 플로팅 레이어 위에 띄웁니다.
```js
var modalContent = '<div id="modal">modal layer<button>close</button></div>';

layer.setContent(modalContent);
layer.setBound({top: 50, left: 50, width: 200, height: 150});
```

**[Step 4]** 액션에 따라 다음 API를 호출해 플로팅 레이어의 상태를 변경합니다. 
```js
layer.show(); // 모달창 show
layer.hide(); // 모달창 hide
```

자세한 동작 확인은 [Sample Page](https://nhnent.github.io/tui.component.floatinglayer/latest/tutorial-default.html)에서 확인할 수 있습니다.


### 플로팅 레이어 제거하기
다음 한 줄이면 페이지 상에서 플로팅 레이어를 제거할 수 있습니다.
```js
layer.destroy();
```