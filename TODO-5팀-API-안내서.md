## 최신 배포 시간 4/17 09:30 PM

## 문서의 목적

* TODO 5팀 프로젝트 API를 안내하는 문서입니다.
* API의 메인 링크는 다음과 같습니다. 8080 포트를 꼭 붙여주세요. ec2-13-209-180-92.ap-northeast-2.compute.amazonaws.com:8080
* API의 상태를 업데이트 하는 자동화 문서의 링크는 다음과 같습니다. ec2-13-209-180-92.ap-northeast-2.compute.amazonaws.com:8080/swagger-ui.html
* API의 IP주소는 다음과 같습니다. http://13.209.180.92:8080/



## API 문서 안내

### 기능 목록

- [x] TASK CRUD
- [x] TASK MOVE
- [x] CATEGORY CRUD
- [ ] CREATE ACTIVITY
- [ ] READ ACTIVITY



## 각 요청에 대한 응답 기본 형식

- 각 요청의 응답에 대한 기본 형식 예시 입니다.
- 기능에 대한 자세한 응답 형식은 각 세부 항목에서 확인할 수 있습니다.

### SUCCESS

```
{		
    "status": true,	 //성공: true, 실패: false
    "data": 1      // 요청 성공시 해당 Task 또는 Category의 id 값이 반환 됩니다.
}
```



### FAILED

```
{
    "status": false,			// 실패: false
    "data": "RESOURCE NOT FOUND !!"	// 에러 메시지 반환
}
```

#### 다음 배포 때 수정 필요사항
```
{		
    "status": true,	 //성공: true, 실패: false
    "data": 1      // data 필드에 들어가는 형식을 int 또는 string으로 통일 예정.
}
```



## 현재 존재하는 카테고리 정보 및 그에 따른 태스크 전체 가져오기

### HTTP REQUEST

```http
GET /api/category/all HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```



### REQUEST BODY

- NONE

  

### RESPONSE BODY

```
{
    "status": true,
    "data": [
        {
            "id": 1,
            "name": "todo",
            "task": [
                {
					"id": 1,
                    "title": "THIS IS A TEST",
                    "content": "THIS IS A CONTENT",
                    "priority": 1,
                    "author": "test",
                    "categoryTo": 0, // Default 값: 0 (무시해도 되는 값)
                    "categoryFrom": 0, // Default 값: 0 (무시해도 되는 값)
                    "categoryNum": 1,
                    "deleted": false // Task에 대한 삭제 여부 입니다. false인 경우 출력하고, true인 경우 출력하지 않습니다. (soft delete)
                }
            ],
            "deleted": false
        },
        {
            "id": 2,
            "name": "새로운 카테고리 2",
            "task": [
                {
                    "id": 2,
                    "title": "테스트 제목",
                    "content": "테스트 내용",
                    "priority": 1,
                    "author": "jypthemiracle",
                    "categoryTo": 0,     // Default 값: 0 입니다.
                    "deleted": true      // Task에 대한 삭제 여부 입니다.
                },
                {
                    "id": 3,
                    "title": "테스트 제목",
                    "content": "테스트 내용",
                    "priority": 2,
                    "author": "jypthemiracle",
                    "categoryTo": 0,
                    "deleted": false     // Task에 대한 삭제 여부 입니다.
                }
            ],
            "deleted": false             // Category에 대한 삭제 여부 입니다.
        },
        {
            "id": 3,
            "name": "새로운 카테고리 2",
            "task": [],
            "deleted": false
        }
    ]
}
```

### 특이사항 (미해결점)

- 모든 category를 출력할 때 각 category가 보유하고 있는 task 중, deleted 값이 false인 값들만 리턴을 하려고 했으나, 해당 기능의 복잡성으로 인해 미구현 상태 입니다. 따라서 현재는 isDeleted의 값에 상관 없이 모든 task를 함께 리턴 합니다. 추후 수정하여 반영 예정 입니다.



## 카테고리 인덱스 별로 보유하고 있는 태스크 가져오기

* 특정 번호의 카테고리가 보유하고 있는 태스크를 가져옵니다. 요청 시에는 URL 'categoryId' 인자에 카테고리 번호를 명시해야 합니다.

### HTTP REQUEST

```http
GET /api/category/{categoryId}/all HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```



### REQUEST BODY

- NONE



### RESPONSE BODY

```
{
    "status": true,
    "data": {
        "categoryId": 1,
        "categoryName": "todo",
        "task": [
            {
                "id": 1,
                "title": "THIS IS A TEST",
                "content": "THIS IS A CONTENT",
                "priority": 1,
                "author": "test",
                "categoryFrom": 0,
                "categoryTo": 0,
                "categoryNum": 1,
                "deleted": false
            },
            {
                "id": 1,
                "title": "THIS IS A TEST",
                "content": "THIS IS A CONTENT",
                "priority": 1,
                "author": "test",
                "categoryFrom": 0,
                "categoryTo": 0,
                "categoryNum": 1,
                "deleted": false
            }
        ]
    }
}
```



## 카테고리 하나 추가하기

* 새로운 카테고리 하나를 추가합니다. 카테고리 제목의 경우 "새로운 카테고리" 로 기본 값이 지정 됩니다.
* 요청이 정상적으로 이루어졌다는 메시지가 반환됩니다.

### HTTP REQUEST

```http
POST /api/category/add HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```

### REQUEST BODY

- NONE



### RESPONSE BODY

```
{
    "status": true,
    "data": {
        "id": 3,
        "name": "새로운 카테고리",
        "task": [],
        "deleted": false
    }
}
```

### 특이사항 (미해결점 및 개선해야 할 사항)

- RESPONSE BODY에 id, status, data만 반환 하도록 수정이 요구 됨



## 카테고리 하나 삭제하기

* 특정 카테고리 번호의 카테고리를 삭제합니다. 요청 시에는 'categoryId' 인자에 카테고리 번호를 명시해야 합니다.
* 카테고리의가 삭제되면, Database에서 제거 되는 것이 아닌 isDeleted 컬럼의 값이 'true'로 변환 됩니다.

```http
POST /api/category/{categoryId}/delete HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```



### REQUEST BODY

```
{
	"isDeleted": true
}
```



### RESPONSE BODY

```
{
  "status": true,
  "data": 1      // 요청 성공시 해당 Task 또는 Category의 id 값이 반환 됩니다.
}
```


## 태스크 하나의 정보 보기

* 특정 카테고리 번호의 카테고리의 정보를 확인합니다. 요청 시에는 URL의 'taskId' 인자에 카테고리 번호를 명시해야 합니다.

### HTTP REQUEST

```http
GET /api/task/{taskId}/show HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```



### REQUEST BODY

- NONE



### RESPONSE BODY

```
{
    "status": true,
    "data": {
        "id": 1,
        "title": "THIS IS A TEST",
        "content": "THIS IS A CONTENT",
        "priority": 1,
        "author": "test",
        "categoryFrom": 0,
        "categoryTo": 0, // 0값은 기본값으로서, 없다(null)를 사용합니다.
        "categoryNum": 1,
        "deleted": false
    }
}
```





## 태스크 하나 추가하기

* 주의: task add 요청 시, 서버에 미리 등록해놓은 유저를 author 필드에 넣어서 보내야 합니다.
```
"author" = "jypthemiracle"
또는
"author" = "test"
```

### HTTP REQUEST

```http
POST /api/task/add HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```



### REQUEST BODY
* 다른 edit, delete 등 CRUD 기능과는 달리 add의 기능을 실행할 경우에만 해당 태스크의 아이디가 반환됨에 유의하시기 바랍니다.

```
{
	"title": "THIS IS A TEST",
	"content": "THIS IS A CONTENT",
	"author": "test", //author에 "test" 또는 "jypthemiracle"
	"categoryNum": 1
}
```

### 특이사항 (미해결점 및 개선해야 할 사항)

- id, status, data 형식으로 출력 해야 함

  

### RESPONSE BODY

```
{		
  "status": true,
  "data": 1      // 요청 성공시 해당 Task 또는 Category의 id 값이 반환 됩니다.
}
```



## 태스크 하나 수정하기

* 특정 태스크 번호의 태스크를 수정합니다. 요청 시에는 URL 'taskId' 인자에 태스크 번호를 명시해야 합니다

  

### HTTP REQUEST

```http
POST /api/task/{taskId}/edit HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```



### REQUEST BODY

```

{
  "author": "string", //사용하지 않는 값입니다.
  "categoryFrom": 0, //사용하지 않는 값입니다.
  "categoryNum": 0, //사용하지 않는 값입니다.
  "categoryTo": 0, //사용하지 않는 값입니다.
  "content": "string", // 수정 요청 할 Task의 content, 값이 존재하지 않을 경우 null
  "title": "string" // 수정 요청 할 Task의 title, 값이 존재하지 않을 경우 null
}
```

### 특이사항 (미해결점 및 개선해야 할 사항)

- 반환을 id, status, data 형식으로 수정 필요



### RESPONSE BODY	

```
{
  "status": true,
  "data": null      // 정상처리된 경우 null로 표기되며, 별도의 아이디가 표기되지 않습니다.
}
```



## 태스크 하나 삭제하기

* 특정 태스크 번호의 태스크를 삭제합니다. 요청 시에는 'taskId' 인자에 태스크 번호를 명시해야 합니다.

### HTTP REQUEST

```http
POST /api/task/{taskId}/delete HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```



### REQUEST BODY

- NONE



### RESPONSE BODY

```
{
  "status": true,
  "data": null      // 정상처리된 경우 null로 표기되며, 별도의 아이디가 표기되지 않습니다.
}
```

### 특이사항 (미해결점 및 개선해야 할 사항)

- REQUEST BODY가 존재하지 않음.
- 카테고리 삭제 요청과 같이 요청 형식을 다음과 같은 형식으로 통일하는 수정이 요구 됨

```
{
	"isDeleted": true
}
```



## 태스크 하나 이동하기

- 특정 태스크 하나를 특정 카테고리 하나로 이동 합니다. URL 'taskId' 인자에 이동 시킬 태스크 번호를 명시해야 합니다. 

### HTTP REQUEST

```http
POST /api/task/{taskId}/move HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```



### REQUEST BODY

```
{
	"categoryFrom": 3, //categoryFrom: 현재 {taskId} 의 task가 존재하고 있는 카테고리 번호(id)입니다. 
	"categoryTo": 1, //categoryTo: 현재 {taskId} 의 task가 이동하고자 하는 카테고리 번호(id)입니다. 
	"priority": 2 // 현재 {taskId} 의 task가 이동하고자 하는 카테고리 번호(id)에서, 해당 카테고리의 순위(인덱스)를 의미합니다.
}
```



### RESPONSE BODY

```
{
    "status": true,
    "data": null
}
```

## 사용자 활동정보 보기 (현재 배포 준비 중입니다.)

* 특정 유저의 활동정보를 보여줍니다. 요청 시에는 URL 'userId' 인자에 유저 번호를 명시해야 합니다.
* 현재 서버에 한 명의 유저만 등록되어 있는 상태이므로, userId는 1만 유효합니다. 즉, ```api/user/1/activity```만 사용이 가능합니다.
* activity는 다음의 아이템이 있습니다. 정보의 변화 유형을 나타냅니다. 필드값은 한글로 표기됩니다.
  - ADD 추가
  - REMOVE 삭제
  - MOVE 이동
  - UPDATE 수정
* target에는 다음의 아이템이 있습니다. 정보의 종류 유형을 나타냅니다. 필드값은 영어로 표기됩니다.
  - CATEGORY CATEGORY
  - TASK TASK
* 사용자는 현재 서버에 한 명만 등록된 다음의 유저만 출력됩니다.
  - ```userName: jypthemiracle```
* ```userName```이 ```entity```를 ```activity```하게 시켰다. 의 형태로 해석하시면 됩니다.
* 이동(MOVE)가 아닌 activity의 경우, 태스크의 컬럼 이동 번호 'categoryTo'와 'categoryFrom' 의 정보가 ```null```로 취급됩니다.
* ```targetTitle```은 Activity가 일어난 태스크 및 카테고리의 제목입니다.
* 가장 먼저 일어난 액티비티를 기준으로 최신으로 정렬되며, 시간 포맷은 ```"YYYY-MM-DD hh:mm:ss"``` 입니다.

### HTTP REQUEST
```http
GET /api/user/{userId}/activity HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```



### RESPONSE BODY
* 태스크에 관한 모든 작업에 대한 액티비티의 경우 ```categoryTo```가 명시됩니다.
* 이동의 경우 기존과 같이 ```categoryFrom```은 이동하기 전의 카테고리 번호, ```categoryTo```는 이동한 후의 카테고리 번호를 의미합니다.
* 추가, 삭제, 수정의 경우 ```categoryTo```는 태스크가 현재 소속된 카테고리 번호를 의미합니다.

```
[
    {
        "userName": "jypthemiracle",
        "target": "TASK",
        "action": "삭제",
        "categoryFrom": null,
        "categoryTo": 1, //삭제된 태스크가 원래 존재했던 카테고리 번호를 의미합니다. 소프트 삭제이므로 실제로 삭제되지는 않고 불리언값만 바뀝니다.
        "createdTime": "2020-04-16 22:16:04",
        "targetTitle": "test"
    },
    {
        "userName": "jypthemiracle",
        "target": "TASK",
        "action": "추가",
        "categoryFrom": null,
        "categoryTo": 1, //추가된 태스크가 새로이 존재하게 되는 카테고리 번호를 의미합니다.
        "createdTime": "2020-04-16 22:15:47",
        "targetTitle": "test"
    },
    {
        "userName": "jypthemiracle",
        "target": "TASK",
        "action": "추가",
        "categoryFrom": null,
        "categoryTo": 1,
        "createdTime": "2020-04-16 22:15:46",
        "targetTitle": "test"
    },
    {
        "userName": "jypthemiracle",
        "target": "CATEGORY",
        "action": "추가",
        "categoryFrom": null,
        "categoryTo": null,
        "createdTime": "2020-04-16 22:15:19",
        "targetTitle": "새로운 카테고리 2"
    },
    {
        "userName": "jypthemiracle",
        "target": "TASK",
        "action": "추가",
        "categoryFrom": null,
        "categoryTo": 1, //추가된 태스크가 새로이 존재하게 되는 카테고리 번호를 의미합니다.
        "createdTime": "2020-04-16 22:15:15",
        "targetTitle": "test"
    }
]
```

## userId를 명시하지 않고 전체 유저의 액티비티를 반환하는 URL
* 액티비티는 모든 유저의 정보를 userId 명시 없이 보여주는 URL을 추가할 예정입니다.
* 현재 우리 프로젝트는 가짜 유저 1명의 데이터만 보유하고 있으므로 ```jypthemiracle``` 이름의 테스트 유저만 출력됩니다.

### HTTP REQUEST
```http
GET /api/activity/all HTTP/1.1
Host: 13.209.180.92:8080
Authorization: none
```

### RESPONSE BODY
```
[
    {
        "userName": "jypthemiracle",
        "target": "TASK",
        "action": "삭제",
        "categoryFrom": null,
        "categoryTo": 1, //삭제된 태스크가 원래 존재했던 카테고리 번호를 의미합니다. 소프트 삭제이므로 실제로 삭제되지는 않고 불리언값만 바뀝니다.
        "createdTime": "2020-04-16 22:16:04",
        "targetTitle": "test"
    },
    {
        "userName": "jypthemiracle",
        "target": "TASK",
        "action": "추가",
        "categoryFrom": null,
        "categoryTo": 1, //추가된 태스크가 새로이 존재하게 되는 카테고리 번호를 의미합니다.
        "createdTime": "2020-04-16 22:15:47",
        "targetTitle": "test"
    },
    {
        "userName": "jypthemiracle",
        "target": "TASK",
        "action": "추가",
        "categoryFrom": null,
        "categoryTo": 1,
        "createdTime": "2020-04-16 22:15:46",
        "targetTitle": "test"
    },
    {
        "userName": "jypthemiracle",
        "target": "CATEGORY",
        "action": "추가",
        "categoryFrom": null,
        "categoryTo": null,
        "createdTime": "2020-04-16 22:15:19",
        "targetTitle": "새로운 카테고리 2"
    },
    {
        "userName": "jypthemiracle",
        "target": "TASK",
        "action": "추가",
        "categoryFrom": null,
        "categoryTo": 1, //추가된 태스크가 새로이 존재하게 되는 카테고리 번호를 의미합니다.
        "createdTime": "2020-04-16 22:15:15",
        "targetTitle": "test"
    }
]
```