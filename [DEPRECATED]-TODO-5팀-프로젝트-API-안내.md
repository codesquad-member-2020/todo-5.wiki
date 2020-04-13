# 이 문서는 이제 DEPRECATED가 되었습니다.
* 아래의 문서 링크를 확인해주세요. https://github.com/codesquad-member-2020/todo-5/wiki/TODO-5%ED%8C%80-API-%EC%95%88%EB%82%B4%EC%84%9C
## 현재 테스트 API 상태입니다.
## 문서의 목적
* TODO 5팀 프로젝트 API를 안내하는 문서입니다.
* API의 메인 링크는 다음과 같습니다. 8080 포트를 꼭 붙여주세요. ec2-13-209-180-92.ap-northeast-2.compute.amazonaws.com:8080
* API의 상태를 업데이트 하는 자동화 문서의 링크는 다음과 같습니다. ec2-13-209-180-92.ap-northeast-2.compute.amazonaws.com:8080/swagger-ui.html
* API의 IP주소는 다음과 같습니다. http://13.209.180.92:8080/

## API 문서 안내
* 이번 API에서 제공되는 기능은 다음과 같습니다. 현재 인터페이스(테스트)가 배포 중이며, 가짜 데이터가 넘어옵니다.
* 실제 CRUD 요청은 동작되지 않습니다.
	- [x] 현재 존재하는 카테고리 갯수 체크
	- [x] 현재 존재하는 카테고리 중 한 개 카테고리 추가 (요청 시 ```valid = true``` 반환)
	- [x] 현재 존재하는 카테고리 중 한 개 카테고리 삭제 (요청 시 ```valid = true``` 반환)
	- [x] 현재 존재하는 특정 카테고리의 전체 테스크 반환
	- [x] 현재 존재하는 태스크 중 태스크 인덱스 선택하여 해당 태스크 정보 보기
	- [x] 현재 존재하는 태스크 중 태스크 인덱스 선택하여 해당 태스크 정보 수정 (요청 시 ```valid = true``` 반환)
	- [x] 현재 존재하는 태스크 중 태스크 인덱스 선택하여 해당 태스크 정보 삭제 (요청 시 ```valid = true``` 반환)
	- [x] 현재 존재하는 태스크 중 테스크 인덱스 하나 추가

## 현재 존재하는 카테고리 정보 및 그에 따른 태스크 전체 가져오기
```
GET /api/category/all HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```

* 다음과 같은 응답이 예상됩니다.
```
{
	"status": true,
	"data": [{
			"id": 1,
			"name": "todo",
			"tasks": [{
					"title": "github 공부하기",
					"content": "호눅스 짱짱맨이에요.",
					"userName": "crongro",
					"priority": 1,
					"deleted": false,
					"id": 1
				},
				{
					"title": "swift 공부하기",
					"content": "JK 짱짱맨이에요.",
					"userName": "crongro",
					"priority": 2,
					"deleted": false,
					"id": 2
				},
				{
					"title": "java 공부하기",
					"content": "pobi 짱짱맨이에요.",
					"userName": "crongro",
					"priority": 3,
					"deleted": false,
					"id": 3
				}
			]
		},
		{
			"id": 2,
			"name": "doing",
			"tasks": [{
					"title": "github 공부하기",
					"content": "호눅스 짱짱맨이에요.",
					"userName": "crongro",
					"priority": 1,
					"deleted": false,
					"id": 1
				},
				{
					"title": "swift 공부하기",
					"content": "JK 짱짱맨이에요.",
					"userName": "crongro",
					"priority": 2,
					"deleted": false,
					"id": 2
				},
				{
					"title": "java 공부하기",
					"content": "pobi 짱짱맨이에요.",
					"userName": "crongro",
					"priority": 3,
					"deleted": false,
					"id": 3
				}
			]
		},
		{
			"id": 3,
			"name": "done",
			"tasks": [{
					"title": "github 공부하기",
					"content": "호눅스 짱짱맨이에요.",
					"userName": "crongro",
					"priority": 1,
					"deleted": false,
					"id": 1
				},
				{
					"title": "swift 공부하기",
					"content": "JK 짱짱맨이에요.",
					"userName": "crongro",
					"priority": 2,
					"deleted": false,
					"id": 2
				},
				{
					"title": "java 공부하기",
					"content": "pobi 짱짱맨이에요.",
					"userName": "crongro",
					"priority": 3,
					"deleted": false,
					"id": 3
				}
			]
		}
	]
}
```

## 카테고리 인덱스 별로 보유하고 있는 태스크 가져오기
* 특정 번호의 카테고리가 보유하고 있는 태스크를 가져옵니다. 요청 시에는 ```num``` 인자에 카테고리 번호를 명시해야 합니다.

```
GET /api/category/num/all HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```

* 다음과 같은 응답이 예상됩니다.
```
{
	"status": true,
	"data": [{
			"title": "github 공부하기",
			"content": "호눅스 짱짱맨이에요.",
			"userName": "crongro",
			"priority": 1,
			"id": 1
		},
		{
			"title": "swift 공부하기",
			"content": "JK 짱짱맨이에요.",
			"userName": "crongro",
			"priority": 2,
			"id": 2
		},
		{
			"title": "java 공부하기",
			"content": "pobi 짱짱맨이에요.",
			"userName": "crongro",
			"priority": 3,
			"id": 3
		}
	],
	"categoryName": "todo",
	"categoryId": 1
}
```
## 카테고리 하나 추가하기
```
GET /api/category/add HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```
* 새로운 카테고리 하나를 추가합니다. 카테고리 제목의 경우 현재 존재하는 가장 마지막 카테고리 번호에서 +1 로 결정됩니다. (예: 새로운 카테고리 5)
* 테스트 API에서는 실제 CRUD가 일어나지는 않고, 대신 요청이 정상적으로 이루어졌다는 메시지가 반환됩니다.
* 다음의 응답이 예상됩니다.
```
{
  "status": true,
  "data": null
}
```

## 카테고리 하나 삭제하기
```
GET /api/category/{num}/delete HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```
* 특정 카테고리 번호의 카테고리를 삭제합니다. 요청 시에는 ```num``` 인자에 카테고리 번호를 명시해야 합니다.
* 테스트 API에서는 실제 CRUD가 일어나지는 않고, 대신 요청이 정상적으로 이루어졌다는 메시지가 반환됩니다.
* 다음의 응답이 예상됩니다.
```
{
  "status": true,
  "data": null
}
```

## 태스크 하나의 정보 보기

```
GET /api/task/{num}/show HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```
* 특정 카테고리 번호의 카테고리의 정보를 확인합니다. 요청 시에는 ```num``` 인자에 카테고리 번호를 명시해야 합니다.
* 다음의 응답이 예상됩니다.
```
{
  "status": true,
  "data": {
    "id": 1,
    "title": "github 공부하기",
    "content": "호눅스 짱짱맨이에요.",
    "userName": "crongro",
    "priority": 1,
    "deleted": false // 지워지지 않았음을 보여줍니다. false일 경우 미삭제, true일 경우 삭제입니다.
  }
}
```

## 태스크 하나 추가하기
```
POST /api/task/add HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```
* 다음의 POST 요청을 보내주세요.
```
{
  "title": "테스트 제목",
  "content": "테스트 내용",
  "userName": "crongro",
  "priority": 2,
  "categoryNum": 3
}
```

* 다음의 응답이 예상됩니다.
```
{
  "status": true,
  "data": null
}
```

## 태스크 하나 수정하기
```
GET /api/task/{num}/edit HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```
* 특정 태스크 번호의 태스크를 수정합니다. 요청 시에는 ```num``` 인자에 카테고리 번호를 명시해야 합니다.
* 테스트 API에서는 실제 CRUD가 일어나지는 않고, 대신 요청이 정상적으로 이루어졌다는 메시지가 반환됩니다.
#### 다음의 요청이 필요합니다. 
* ```content``` 리스트 내부에 ```modifiedTitle```과 ```modifiedContent``` 를 통해 수정된 내용을 JSON 요청에 명시해주어야 합니다. 프론트 단에서 수정된 제목 또는 수정된 내용이 있는 경우에만 넣어서 보내주시면 되며, 없는 경우 null 값으로 발송해주세요.
```
{
	"content": [
		"modifiedTitle": "수정된 제목입니다.",
		"modifiedContent": "수정된 내용입니다."
	]
}
```
* 다음의 응답이 예상됩니다.
```
{
  "status": true,
  "data": null
}
```

## 태스크 하나 삭제하기
```
GET /api/task/{num}/delete HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```
* 특정 태스크 번호의 태스크를 삭제합니다. 요청 시에는 ```num``` 인자에 카테고리 번호를 명시해야 합니다.
* 테스트 API에서는 실제 CRUD가 일어나지는 않고, 대신 요청이 정상적으로 이루어졌다는 메시지가 반환됩니다.
* 다음의 응답이 예상됩니다.
```
{
  "status": true,
  "data": null
}
```

## 사용자 활동정보 보기
```
GET /api/member/{num}/activity HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```
* 특정 유저의 활동정보를 보여줍니다. 요청 시에는 ```num``` 인자에 유저 번호를 명시해야 합니다.
* activity는 다음의 아이템이 있습니다.
	- ADD 추가
	- REMOVE 삭제
	- MOVE 이동
	- UPDATE 수정
* 이동(MOVE)가 아닌 activity의 경우, 태스크의 컬럼 이동 번호(```categoryFrom```, ```categoryTo```)의 정보가 ```null```로 취급됩니다.
* 다음의 응답이 예상됩니다.
```
{
  "status": true,
  "data": [
    {
      "userName": "sigrid",
      "actionName": "ADD",
      "categoryFrom": null,
      "categoryTo": null,
      "createdTime": "2020-04-05 12:30:32",
      "taskTitle": "github 공부하기"
    },
    {
      "userName": "sigrid",
      "actionName": "REMOVE",
      "categoryFrom": null,
      "categoryTo": null,
      "createdTime": "2020-04-06 12:30:32",
      "taskTitle": "java 공부하기"
    },
    {
      "userName": "sigrid",
      "actionName": "MOVE",
      "categoryFrom": 2,
      "categoryTo": 3,
      "createdTime": "2020-04-07 12:30:32",
      "taskTitle": "swift 공부하기"
    }
  ]
}
```