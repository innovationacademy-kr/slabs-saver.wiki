### sequelizer를 통해 db에서 데이터 추출하기

```jsx
//todayController.js:42

const todayPageDesking = async (req, res) => {
	const currentUser = await getCurrentUser(req.user.id);
	let words = await Words.findAll({ //Word 테이블의 정보를 모두 가져온다.
		attributes: ['id', 'word', 'status','createdAt'], //해당 컬럼의 데이터들만 가져온다.
		include:[ //데이터를 조인한다.
			{
				model: Author, 
				attributes: ['id', 'name'] //Author 데이터의 id와 name만 가져온다.
			},
			{
				model: TodayWord,
				attributes: ['id', 'date']
			},
		],
		where:{ //데이터의 값을 선별한다.
			status:{
      			[Op.or]: [2, 3] //status가 2나 3인 데이터만 추출한다.
    		}
		}
	});
```

- 쿼리 대신 sequelizer 명령어를 통해서 db를 promise객체로 받아올 수 있다. promise 객체이기 때문에 async await 문법을 사용해 데이터를 불러올 수 있다.
- `attribute` , `include`, `status` 외에 데이터를 불러오는 다양한 조건은 sequelizer문서를 통해 더 자세히 알 수 있다.

### sequelizer 객체의 문제점

```jsx
//todayController.js:64

words = words.map((item) => {
		if (item.TodayWord){
			item.TodayWord.date = moment(item.TodayWord.date).format('YYYY-MM-DD');
			//moment로 값을 수정해줘도 제대로 날짜 셋팅이 안된다.
		} else {
			item.TodayWord = { date: "" };
		}
		return item;
	});
```

- 위에서 가져온 sequelizer 객체의 값을 수정하고자할 때, sequelizer 객체가 model에대한 정보를 모두 포함하고있어서, 원하는대로 수정이 되지 않는다.

```jsx
item.**dataValues**.TodayWord.date = moment(item.TodayWord.date).format('YYYY-MM-DD');
```

- 위처럼 객체 내부의 dataValues 객체에 접근해서 값을 할당하면 문제가 해결되는데, 그러면 코드가 너무 길고 지저분해진다.

```jsx
//note : sequelizer 객체의 dataValues에 접근해야 값 수정 변형 가능
	words = words.map((item) => {
		item = item.get({plain: true})
		//note: sequelizer 객체의 dataValues의 값만 가져옴
		if (item.TodayWord){
			item.TodayWord.date = moment(item.TodayWord.date).format('YYYY-MM-DD');
		} else {
			item.TodayWord = { date: "" };
		}
		return item;
	});
```

- 최종적인 해결책으로, .get({plain: true})를 넣어주면 객체에 dataValues 내부 값만 남아있게 되고, 코드가 더욱 깔끔해진다.

---

### 참고

[https://velog.io/@cadenzah/series/Sequelize-API-Document](https://velog.io/@cadenzah/series/Sequelize-API-Document)