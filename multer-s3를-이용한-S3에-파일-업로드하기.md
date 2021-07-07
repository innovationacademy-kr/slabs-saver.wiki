|작성자|작성일시|
|-|-|
| padawanr0k | 2021-07-07 |

[Multer](https://github.com/expressjs/multer/blob/master/doc/README-ko.md)는 파일 업로드를 위해 사용되는 multipart/form-data 를 다루기 위한 node.js 의 **미들웨어** 입니다. 효율성을 최대화 하기 위해 busboy 를 기반으로 하고 있습니다.

현재 프로젝트에서는 multer를 사용해 AWS S3서비스에 업로드 하는것을 간편하게 도와주는 multer-s3를 사용하고 있습니다.

multer-s3를 사용해 구현한 미들웨어는 다음과 같습니다.

```javascript
let AWS = require("aws-sdk");
const path = require("path");
AWS.config.loadFromPath(path.join(__dirname, "../../config/awsconfig.json")); // 인증을 위한 json
let s3 = new AWS.S3();
let multer = require("multer");
let multerS3 = require('multer-s3');

/**
 * s3ImageUpload.single('picture')  사용하는곳에서는 이런식으로 사용한다.
 * 프론트에서 FormData를 사용해 전달하는데 그때 이미지를 넣은 key값을 파라미터로 전달해주면된다.
 */
let s3ImageUpload = (config) => multer({
	storage: multerS3({
		s3: s3,
		bucket: "swlabs-saver",// 버케싱름
		key: function (req, file, cb) {
			const extension = path.extname(file.originalname);
			// 파일명 전달
			const filename = Date.now().toString() + extension;
			const folder = config.folder ? `${config.folder}/` : '';
			cb(null, folder + filename)
		},
		acl: 'public-read', // 권한 설정
		contentType: multerS3.AUTO_CONTENT_TYPE // 파일의 메타데이터중 content-type 설정을 자동으로 맞춰줌
	})
})

module.exports = {
	s3ImageUpload
}
```


사용하는곳에서는 다음과 같이 사용합니다.
```javascript
```