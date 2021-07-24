![swipe_refresh](https://user-images.githubusercontent.com/53016167/126866368-5eddffbc-e073-4776-aba4-e73af81c2aa7.gif)
   
컨트롤러 class 에서 다음과 같이 UIRefreshControl 변수를 선언해준다.   
```
let refreshControl = UIRefreshControl()
```
   
이후 viewDidLoad 함수에서, 페이지가 로드 이후의 코드에 다음과 같이 추가한다.   
```
refreshControl.addTarget(self, action: #selector(reloadWebView(_:)), for: .valueChanged)
webView.scrollView.addSubview(refreshControl)
```
   
위를 통해 refreshControl은 스크롤을 통해 reloadWevView (object C) 함수를 수행하게 되는데,   
그 함수는 다음과 같다. 컨트롤러 class에 추가해주자.   
```
 @objc func reloadWebView(_ sender: UIRefreshControl) {
        webView.reload()
        sender.endRefreshing()
    }
```