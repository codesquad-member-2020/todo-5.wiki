# 04/17 09:20AM 배포 완료되었습니다.
# 공식 문서를 참고해주세요.
* https://github.com/codesquad-member-2020/todo-5/wiki/TODO-5%ED%8C%80-API-%EC%95%88%EB%82%B4%EC%84%9C
# TODO 5팀 프로젝트 다음 배포버전 안내
## 4월 17일 오전 신규 배포 예정.
* 현재 4월 17일 오전에 배포가 예정인 버전은 BE 측에서 로컬로 테스트하고 있습니다.
* BE 측에서 다른 팀원의 요구사항을 최대한 반영하고자 하고 있습니다. API 스펙이 자꾸 바뀌다 보니 소통의 어려움이 있는 것으로 보아, 앞으로는 다음 배포버전 이전에 다음 배포버전에 대한 안내문서를 배포하고자 합니다.
* 해당 문서의 내용이 반영된 기능이 배포될 예정입니다.

## 4월 17일 오전 배포 예정인 예정판에서 수정되는 사항
* 모든 배포는 배포 진행 전 슬랙 메시지를 통해 공지될 예정입니다.

### 1. 삭제 액티비티가 기록되지 않는 버그 수정 예정
* 4월 16일 21시 배포 버전(현재)에서는 삭제 태스크가 기록되지 않습니다. 다음 배포판 때 수정될 예정입니다.

### 2. 액티비티 기능에서 ResponseBody의 Action이 한글로 수정될 예정
* 요청에 따라 다음 배포판(4월 17일 오전) 에서 action이 한글로 수정될 예정입니다. (추가, 삭제, 수정, 이동)
* target 필드는 한글로 수정되지 않으며 4월 16일 21시 배포판과 동일하게 영어로 유지됩니다.
* action 필드는 4월 17일 오전 배포판에서 다음과 같이 수정될 예정입니다.
```
ADD 추가
REMOVE 삭제
MOVE 이동
UPDATE 수정
```
```
[
    {
        "userName": "jypthemiracle",
        "target": "TASK",
        "action": "삭제",
        "categoryFrom": null,
        "categoryTo": 1,
        "createdTime": "2020-04-16 22:16:04",
        "targetTitle": "test"
    },
    {
        "userName": "jypthemiracle",
        "target": "TASK",
        "action": "추가",
        "categoryFrom": null,
        "categoryTo": 1,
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
        "categoryTo": 1,
        "createdTime": "2020-04-16 22:15:15",
        "targetTitle": "test"
    }
]
```

### 3. 액티비티 기능에서 태스크와 관련된 액티비티는 모두 CategoryTo를 명시할 예정(null값을 반환하지 않음)

* 요청에 따라 태스크에 관한 모든 작업에 대한 액티비티의 경우 categoryTo가 명시될 예정입니다.
* 이동의 경우 기존과 같이 categoryFrom은 이동하기 전의 카테고리 번호, categoryTo는 이동한 후의 카테고리 번호를 의미합니다.
* 추가, 삭제, 수정의 경우 categoryTo는 태스크가 현재 소속된 카테고리 번호를 의미합니다.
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

### 4. userId를 명시하지 않고 전체 유저의 액티비티를 반환하는 URL 추가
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