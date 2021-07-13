서버와 클라이언트가 통신할때 데이터를 객체 형태 그대로 주고받아야 할 때가 있다. 
그럴 때 서버에서 객체를 문자열로 변환해 값이 손실되지 않게 전송하고, 클라이언트에서 해당 문자열을 다시 json으로 해석해서 사용하면 된다. 



### 사용 예

데이터를 문자열로 변환한다.

1. 컨트롤러에서 변환 후 ejs파일에서 parse

    ```jsx
    //authController.js:86

    res.render('author/signup', 
    { 
      title: 'signup', 
      layout: 'layout/adminLayout', 
      user, 
      userJson: JSON.stringify(user), //변환
      POSITION 
    });
    ```

    ```html
    //signup.ejs:64

    <script>
        const user = JSON.parse('<%-userJson%>'); //파싱
     </script>
    ```

2. ejs파일 자체에서 변환

    ```jsx
    //newArticle.ejs:73

    <script>
    	var STATUS = JSON.parse('<%-JSON.stringify(STATUS)%>') //변환과 파싱을 동시에
    </script>
    ```

두 방법의 큰 차이는 없으니 취향껏 진행하면 된다. 

### 주의사항

JSON.stringify가 된 데이터를 JSON.parse할 때 오류가 나는 경우가 있다. 문자열 안에 \n, \t같은 이스케이프 문자가 있을 경우 그렇게 되는데, 그럴 땐 `.replace`를 사용해서 해결해야한다. 

[관련 블로그](https://0taeng.tistory.com/37)