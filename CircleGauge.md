# CircleGauge
 
### Constructor 
#### CircleGauge(options)
  > CircleGauge 객체를 생성한다.  
  > ```javascript 
  > var options = {
  >   lineWidth: 10,
  >   percentage: 70,
  >   radius: 50,
  >   lineColor: '#d500f9',
  >   text: function(value) {
  >     return (parseFloat(value) | 0)  + "%";
  > }
  > var circularBar = new CircleGauge(options);
  > ```
  >  ###### Parameters  
  > * `options` <sub><sup>Object</sub></sup> 
  >   * `bgColor` <sub><sup>String</sub></sup> <sub>: 배경색</sub>  
  >   * `lineColor` <sub><sup>String</sub></sup> <sub>: 퍼센티지 라인색</sub>
  >   * `lineWidth` <sub><sup>Number</sub></sup> <sub>: 퍼센티지 라인 굵기 </sub>
  >   * `radius` <sub><sup>Number</sub></sup> <sub>: 반경 </sub>
  >   * `value` <sub><sup>Number</sub></sup> <sub>: 퍼센티지 초기값 </sub>
  >   * `textColor` <sub><sup>String</sub></sup> <sub>: 내부 텍스트 값 </sub> 
  >   * `textSize` <sub><sup>Number</sub></sup> <sub>: 내부 텍스트 크기 </sub> 
  >   * `showText` <sub><sup>Boolean</sub></sup> <sub>: 내부 텍스트 표시여부 </sub>
  >   * `emptyLineWidth` <sub><sup>Number</sub></sup> <sub>: 빈공간 라인 굵기</sub>
  >   * `emptyLineColor` <sub><sup>String</sub></sup> <sub>: 빈공간 라인 색 </sub>
  >   * 'text' <sub><sup>Function</sub></sup> <sub>: text 값을 정하는 function, value 변화시마다 호출 </sub>
  >  ###### Returns  
  > * `CurcularBar` <sub><sup>Object</sub></sup> 
***  
### Methods 

#### create(target)
  > 타겟 컨테이너 안에 CircularBar를 생성한다.  
  > ```javascript
  > var target = document.getElementById('targetID');
  > var options = {
  >   lineWidth: 10,
  >   percentage: 70,
  >   radius: 50,
  >   lineColor: '#d500f9'
  > }
  > var circleGauge = new CircleGauge(optios).create(target);
  > ```
  >  ###### Parameters  
  > * `target` <sub><sup>Node</sub></sup> <sub>: CircleGauge를 생성할 타깃</sub> 
  >  ###### Returns  
  > * `CircleGauge` <sub><sup>Object</sub></sup>
  
#### val()
  > 현재 퍼센티지 값을 반환한다.   
  > ```javascript
  > circleGauge.val();
  > ```   
  >  ###### Returns  
  > * `value` <sub><sup>Number</sub></sup> <sub>: 현재 설정된 퍼센티지 값</sub> 
  
#### val(value)
  > 현재 퍼센티지 값을 설정한다.(애니메이션 없음)   
  > ```javascript
  > circleGauge.val(20);
  > ```   
  >  ###### Parameters  
  > * `value` <sub><sup>Number</sub></sup> <sub>: 설정할 퍼센티지 값</sub>   
  >  ###### Returns  
  > * `value` <sub><sup>Number</sub></sup> <sub>: 현재 설정된 퍼센티지 값</sub>
  
#### val(value, animation, mseconds, cb)
  > 현재 퍼센티지 값을 설정한다.(애니메이션 있음)   
  > ```javascript
  > circleGauge.val(20, true, 100);
  > ```   
  >  ###### Parameters  
  > * `value` <sub><sup>Number</sub></sup> <sub>: 설정할 퍼센티지 값</sub> 
  > * `animation` <sub><sup>Boolean</sub></sup> <sub>: 애니메이션 여부</sub> 
  > * `mseconds` <sub><sup>Number</sub></sup> <sub>: 애니메이션을 실행할 시간(millisecond)</sub> 
  > * `cb` <sub><sup>Function</sub></sup> <sub>: 애니메이션이 끝났을 때 호출되는 콜백(millisecond)</sub>  
  >  ###### Returns  
  > * `value` <sub><sup>Number</sub></sup> <sub>: 현재 설정된 퍼센티지 값</sub> 

#### text()
  > 현재 내부 텍스트 값을 반환한다.   
  > ```javascript
  > circleGauge.text();
  > ```   
  >  ###### Returns  
  > * `text` <sub><sup>String</sub></sup> <sub>: 설정된 내부 텍스트값</sub>
  
#### text(str)
  > 현재 내부 텍스트 값을 설정한다.   
  > ```javascript
  > circleGauge.text(circleGauge.val() + "%");
  > ```   
  >  ###### Parameters  
  > * `str` <sub><sup>String</sub></sup> <sub>: 설정할 내부 텍스트값</sub>    
  >  ###### Returns  
  > * `text` <sub><sup>String</sub></sup> <sub>: 설정된 내부 텍스트값</sub>   
  
  #### textColor()
  > 현재 내부 텍스트 색을 반환한다.
  > ```javascript
  > circleGauge.textColor();
  > ```
  >  ###### Returns
  > * `color` <sub><sup>String</sub></sup> <sub>: 설정된 내부 텍스트 색</sub>   
  
  #### textColor(color)
  > 현재 내부 텍스트 색을 설정한다.
  > ```javascript
  > circleGauge.textColor('#ff0000');
  > ```
  >  ###### Parameters
  > * `color` <sub><sup>String</sub></sup> <sub>: 설정할 내부 텍스트 색 </sub>
  >  ###### Returns
  > * `color` <sub><sup>String</sub></sup> <sub>: 설정된 내부 텍스트 색 </sub>
  
  #### textSize()
  > 현재 내부 텍스트 크기를 반환한다.
  > ```javascript
  > circleGauge.textSize();
  > ```
  >  ###### Returns
  > * `size` <sub><sup>Number</sub></sup> <sub>: 설정된 내부 텍스트 크기값 </sub>
  
  #### textSize(size)
  > 현재 내부 텍스트 크기를 설정한다.
  > ```javascript
  > circleGauge.textSize(20);
  > ```
  >  ###### Parameters
  > * `size` <sub><sup>Number</sub></sup> <sub>: 설정할 내부 텍스트 크기값 </sub>
  >  ###### Returns
  > * `size` <sub><sup>Number</sub></sup> <sub>: 설정된 내부 텍스트 크기값 </sub>
  
  #### lineWidth()
  > 퍼센티지를 나타내는 선의 굵기를 반환한다.
  > ```javascript
  > circleGauge.lineWidth();
  > ```
  >  ###### Returns
  > * `width` <sub><sup>Number</sub></sup> <sub>: 설정된 퍼센티지 공간 굵기 값 </sub>
  
  #### lineWidth(width)
  > 퍼센티지를 나타내는 선의 굵기를 설정한다.
  > ```javascript
  > circleGauge.lineWidth(20);
  > ```
  >  ###### Parameters
  > * `width` <sub><sup>Number</sub></sup> <sub>: 설정할 퍼센티지 공간 굵기 값 </sub>
  >  ###### Returns
  > * `width` <sub><sup>Number</sub></sup> <sub>: 설정된 퍼센티지 공간 굵기 값 </sub>
  
  #### lineColor()
  > 퍼센티지를 나타내는 선의 색상을 반환한다.
  > ```javascript
  > circleGauge.lineColor();
  > ```
  >  ###### Returns
  > * `color` <sub><sup>String</sub></sup> <sub>: 설정된 퍼센티지 공간 색상 값 </sub>
  
  #### lineColor(color)
  > 퍼센티지를 나타내는 선의 색상을 설정한다.
  > ```javascript
  > circleGauge.lineColor('#ff0000');
  > ```
  >  ###### Parameters
  > * `color` <sub><sup>String</sub></sup> <sub>: 설정할 퍼센티지 공간 색상 값 </sub>
  >  ###### Returns
  > * `color` <sub><sup>String</sub></sup> <sub>: 설정된 퍼센티지 공간 색상 값 </sub>
  
  #### emptyLineWidth()
  > 퍼센티지의 나머지 부분의 굵기를 반환한다.
  > ```javascript
  > circleGauge.emptyLineWidth();
  > ```
  >  ###### Returns
  > * `width` <sub><sup>Number</sub></sup> <sub>: 설정된 빈 공간 굵기 값 </sub>
  
  #### emptyLineWidth(width)
  > 퍼센티지의 나머지 부분의 굵기를 설정한다.
  > ```javascript
  > circleGauge.emptyLineWidth(20);
  > ```
  >  ###### Parameters
  > * `width` <sub><sup>Number</sub></sup> <sub>: 설정할 빈 공간 굵기 값 </sub>
  >  ###### Returns
  > * `width` <sub><sup>Number</sub></sup> <sub>: 설정된 빈 공간 굵기 값 </sub>
  
  #### emptyLineColor()
  > 퍼센티지의 나머지 부분의 굵기를 반환한다..
  > ```javascript
  > circleGauge.emptyLineColor();
  > ```
  >  ###### Returns
  > * `color` <sub><sup>String</sub></sup> <sub>: 설정된 빈 공간 색상 값 </sub>

  #### emptyLineColor(color)
  > 퍼센티지의 나머지 부분의 색상을 설정한다.
  > ```javascript
  > circleGauge.emptyLineColor('#ff0000');
  > ```
  >  ###### Parameters
  > * `color` <sub><sup>String</sub></sup> <sub>: 설정할 빈 공간 색상 값 </sub>
  >  ###### Returns
  > * `color` <sub><sup>String</sub></sup> <sub>: 설정된 빈 공간 색상 값 </sub>
  
  #### bgColor()
  > 현재 내부 텍스트 색을 반환한다.
  > ```javascript
  > circleGauge.bgColor();
  > ```
  >  ###### Returns
  > * `color` <sub><sup>String</sub></sup> <sub>: 설정된 배경 색상 값 </sub>
  
  #### bgColor(color)
  > 현재 내부 텍스트 색을 설정한다.
  > ```javascript
  > circleGauge.bgColor('#ff0000');
  > ```
  >  ###### Parameters
  > * `color` <sub><sup>String</sub></sup> <sub>: 설정할 내부 텍스트 색상 값 </sub>
  >  ###### Returns
  > * `color` <sub><sup>String</sub></sup> <sub>: 설정된 내부 텍스트 색상 값 </sub>

#### radius()
> 반경 값을 반환한다.
> ```javascript
> circleGauge.radius();
> ```
>  ###### Returns
> * `radius` <sub><sup>Number</sub></sup> <sub>: 설정된 반지름 값 </sub>

#### radius(rad)
> 반경 값을 설정, 반환한다.
> ```javascript
> circleGauge.radius(10);
> ```
>  ###### Parameters
> * `rad` <sub><sup>Number</sub></sup> <sub>: 설정할 반지름 값 </sub>
>  ###### Returns
> * `radius` <sub><sup>Number</sub></sup> <sub>: 설정된 반지름 값 </sub>
