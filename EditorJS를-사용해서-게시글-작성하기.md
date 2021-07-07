|작성자|작성일시|
|-|-|
| padawanr0k | 2021-07-07 |

---
## [editor.js](https://editorjs.io/)
- editor.js는 기능이 풍부한 블록스타일의 에디터입니다. (ui가 notion과 비슷합니다) 즉, 단락, 이미지, 목록 등과 같은 여러 요소에 대해 별도의 블록을 생성한다는 의미입니다. 
- 다른 대부분의 에디터들은 HTML태그 자체를 저장합니다. 이와 다르게 editor.js는 글의 내용을 저장할 때 JSON 형식으로 저장하고, 글을 불러올 때도 JSON 형식을 불러와 사용합니다.
```json
{
   "time": 1550476186479,
   // blocks가 해당 게시글을 구성하는 블록들을 나타낸 JSON 정보입니다.
   "blocks": [
      {
         "type": "header",
         "data": {
            "text": "Editor.js",
            "level": 2
         }
      },
      {
         "type": "paragraph",
         "data": {
            "text": "Hey. Meet the new Editor. On this page you can see it in action — try to edit this text. Source code of the page contains the example of connection and configuration."
         }
      },
      {
         "type": "header",
         "data": {
            "text": "Key features",
            "level": 3
         }
      },
}
```



---
### 풍부한 기능 추가하기
- editor.js는 플러그인을 추가하지않으면 문자입력만 가능한 매우 단순한 에디터입니다. 
- 다양한 기능을 위해 [다양한 플러그인](https://github.com/editor-js)이 필요하며, 에디터 UI 생성시 플러그인을 연결해주어야 사용이 가능합니다.
- 현재 사용중인 플러그인은 다음과 같으며 사용법은 각 레포지토리 Readme에 작성되어있습니다.
  - [link](https://github.com/editor-js/link)
    - 문자열에 링크연결을 위해 사용했습니다.
  - [nest-list](https://github.com/editor-js/nested-list)
    - 들여쓰기를 지원하기 위해 사용했습니다.
  - [image](https://github.com/editor-js/image)
    - 기사내부에 이미지를 추가하기 위해 사용했습니다.

---
### 우선적으로 필요한 파일들을 express에서 정적파일로 제공해주어야합니다.
```javascript
// routes/vendor.js
router.use('/editorjsNestedList', express.static(path.join(__dirname, '../node_modules/@editorjs/nested-list/dist')));
router.use('/editorjsImage', express.static(path.join(__dirname, '../node_modules/@editorjs/image/dist')));
router.use('/editorjsLink', express.static(path.join(__dirname, '../node_modules/@editorjs/link/dist')));
router.use('/editorjs', express.static(path.join(__dirname, '../node_modules/@editorjs/editorjs/dist')));
```

---
### 필요한 플러그인파일을 해당 view에서 불러와주어야합니다.
```html
<script src="/vendors/editorjsNestedList/nested-list.js" defer></script> 
<script src="/vendors/editorjsImage/bundle.js" defer></script>
<script src="/vendors/editorjsLink/bundle.js" defer></script> 
```

---
### 가져온 플러그인을 사용합니다.
```javascript
const createEditor = (id, editorContent) => {
	const editor = new EditorJS({
		holder: id,
		data: JSON.parse(editorContent),
		readOnly: true,
		tools: {
			linkTool: {
				class: LinkTool, 
				config: {
					endpoint: '', // 크롤링해오는 기능은 사용하지 않음 (newArticle.ejs에서 css로 버튼 가림)
				}
			},
			list: {
				class: NestedList,
				inlineToolbar: true,
			},
			image: {
				class: ImageTool,
				config: {
					endpoints: {
						byFile: '/articles/upload/image', // 이미지 업로드시 사용할 api endpoint입니다
						byUrl: '/articles/fetch/image', // (현재 사용X, 구현 X) 이미지를 url로 업로드시키는 설정값입니다
					}
				}
			}
		},
	});
	return editor;
}
```
```javascript
const id = {{element의 id어트리뷰트값}};
const content = {{초기 내용}}; // 수정 또는 읽기전용 페이지에서만 필요합니다.
createEditor(id, content)
```



---
### 흐름도
![](http://www.plantuml.com/plantuml/png/NP11IyD048Nl-olcs1ugnMCGAL85AzX3yTPBf2iKaWt43Lwrx46QWf4QAz8K3rKHui6wGWxzHPd9Vt1J3OBNcJVVUszQvzBsPU0wp0wa9mBtbFjC3gN38LzDA9pdsINGufRK1nH9X2yARnHZnPN6P4s9flki66VGs0LISrmf2muytstRqgPP1FGKuwV6vpLWg2bMPg0mJ9dm90U7dqaB1B-0_S5GUdwdLwkNKXgbzFXMnDeG--BaS7F-Ei7fEuRN62wts8zLQThUi_voKg8W_qfDr29-mF4Tz0MEj67XT5dhzBh7zLA1QKQBY6RwDqn5ssbiQDlD9dIF_XSqswfWfM0jBWRcSTy0)

![](http://www.plantuml.com/plantuml/png/PP51Im91583lyolU7r2aeqH8T2h8GzSkHXi4keQETuiXn5reALT5TaD12y73iawnWVsXUM_-GpEe8Unr-DxtFjvKshpMufr6dTKwlEbs6ZTEY_5xNdT0fJvvaSgwGDCGrnBeQKMJfNa37GVu8V15CAOV9SORYYKDCztFe702929CHVb0eDPJYgOgUJKgWTwARH4BdvsMGOSIlP_SGbniW6Q9dlWwNABNGs--7pmksC5yubQVYpBuFkgeL8Bg1NERt86wSyVBknaC8i1LHky1ZIJ50iwlgfV5XrghxTWE_VnbAk7Q1PN4b4gS6VpJnxSv3INiJlEVMJIWsGuO-a2Z00S3BHBi3u1wOrlwtLD95_iB7OvLQf3uLsM9wR3dZJRMJM9km0CXOnN7lJKVzGS0)