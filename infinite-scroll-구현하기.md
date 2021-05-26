# infinite scroll

유저가 기사를 불러올 때 처음에 모든 기사를 불러오지 않고

최초 3개의 기사를 불러오고, 이후의 기사부터는 무한 스크롤을 통해 `비동기적`으로 서버로부터 기사를 받아옵니다.

> 최초 3개의 기사는 임시로 정한 숫자이며 이후 10개 정도로 변경할 예정입니다.

기사를 받아올 때 jquery를 활용하여 구현하였습니다.

```
$(window).scroll(function() {
    console.log($(window).scrollTop(), element.scrollHeight, $(document).height(), $(window).height());
    if ($(window).scrollTop() + DEFAULT_HEIGHT > ($(document).height() - $(window).height()) && !isUsed) { #(1)
      isUsed = !isUsed;
      $.ajax({
        url:`/moreArticles?page=${page}`,
        type:'get',
        success: function(articles) {
          JSON.parse(articles).map(function(article) {
            return articleList.insertAdjacentHTML('beforeend', makeTemplate(article))
          })
        },
        error: function(err) {
          console.error("error");
        }
      });
      isUsed = !isUsed;
      page += ADD_PAGE;
    }
});

```

브라우저에서 스크롤 이벤트를 통해 

#(1) 현재 스크롤의 맨 위쪽 위치 + 기본 높이 > 전체 문서의 높이 - 현재 보고있는 화면의 높이 될 때 서버에 요청을 통해 데이터를 받아옵니다.

추가적으로 스크롤 이벤트는 굉장히 빈번하게 발생하기 때문에 스크롤이 적절한 위치에 도달 했을 때 단 한번만 동작하도록하기 위해서 isUsed 변수를 toggle 하여 활용합니다.

이후 article template에 받아온 기사 데이터로 내용을 채워줍니다.

그리고 생성한 template을 기사 리스트에 추가해줍니다.

# 파일 위치

`public/javascripts/infiniteScroll.js`에서 확인 할 수 있습니다.
