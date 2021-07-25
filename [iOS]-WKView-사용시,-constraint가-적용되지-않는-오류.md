WKView를 사용할 때, safe Area 침범 등 관련된 constraint가 제대로 작동하지 않는 오류가 있다.   
이를 해결하기 위해 여러가지 방법을 시도하였지만, 제대로 수정되지 않았고 결국 viewBound와 window를 이용한 해결방법을 찾았다.   
<br> 
<center><img src="https://user-images.githubusercontent.com/53016167/126889806-f9932e29-ce70-4ac9-8a68-172ec8f28b9e.jpg" width="500"></center>
<br>
window.safeAreaInsets 는 safe area의 길이를 의미한다.   
(window.safeAreaInsets.top 은 위쪽 safe area의 길이를 의미한다.)   
<br>
viewBounds.origin.x 와 viewBounds.origin.y 는 컨텐츠가 시작하는 좌표(x, y)를 의미한다.   
컨텐츠는 좌표(x, y) 부터 시작하여   
viewBounds.size.height 만큼의 높이, viewBounds.size.width 만큼의 너비를 가진다.   
