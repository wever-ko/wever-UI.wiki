## Range Slider

## Examples
 * [W3School- Range Sliders](https://www.w3schools.com/howto/howto_js_rangeslider.asp)
 * [rangeslider.js](http://rangeslider.js.org/)
 * [jquery UI](https://jqueryui.com/slider/)

## Events
 > Range Slider는 마우스 또는 터치로 동작하므로 이벤트 종류에 대해 알아야함
 > * ***mousedown, touchstart, pointerdown*** : 동작 시작
 > * ***mousemove, touchmove, pointermove*** : 동작중
 > * ***mouseup, touchend, pointerup*** : 동작 끝 

## Events 추가하는 방법
```javascript
  var testBtn = document.getElementById("test");
  testBtn.addEventListener("mousedown", function (e) {
     // mousedown 이벤트 발생시 실행되는 부분...
  });
```
