## SVG Sprite 만들기

- SVG Sprite Viewer and Generator 익스텐션 설치.
- sprite로 만들 svg 파일을 모아 놓은 폴더에서 우클릭, Generate SVG Sprite
  (파일명이 svg id가 된다.)
  ![sprite 만들기](https://raw.githubusercontent.com/smatDnepr/SVG-Sprite-Generator/master/images/capture-generator-v2.gif)
- sprite 이미지 미리보기  
  ![sprite 미리보기](https://raw.githubusercontent.com/smatDnepr/SVG-Sprite-Generator/master/images/capture-viewer-v23.gif)

## SvgIcon 컴포넌트 사용하기

```javascript
// tablet, desktop 적용
<svg-icon svg-id="paramount" .size=${[, [65, 20], [112, 34]]}></svg-icon>

// mobile, tablet, desktop 적용. 가로·세로 너비가 같은 경우 두번째 인자 생략
<svg-icon svg-id="search" .size=${[[18], [24], [40]]} centered="true"></svg-icon>
```

- svg-id 속성은 SVG sprite ID 값이 된다.
- .size = [] 배열의 첫번째 요소 배열은 아이콘 모바일 사이즈,  
  두번째 요소 배열은 아이콘 타블렛 사이즈,  
  세번째 요소 배열은 아이콘 데스크탑 사이즈.
- 모바일 아이콘이 없는 경우 첫번째 배열을 비워둔다.
- 배열 안의 배열의 첫번째 요소는 아이콘의 width 값, 두번째 요소는 아이콘의 height 값.  
  height 값을 비워 둘 경우 width 값이 들어간다.
- 파일명 작성 규칙: svgId\_디바이스 예) search_mobile.svg
- 배열의 디바이스 사이즈를 지정해주었으면 해당 디바이스 파일명의 svg 파일이 필요하다.  
  위 예시 코드에서는 타블렛, 데스크탑에 적용되므로 svgId_tablet.svg, svgId_desktop.svg
- 아이콘을 absolute로 띄워 중앙에 위치시킬 때 `centered="true"` 추가
