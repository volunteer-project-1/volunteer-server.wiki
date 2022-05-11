# LIST

## AUTH APIS

```
POST    "/api/v1/auth/local"                로컬 로그인 user
POST    "/api/v1/auth/local/company"        로컬 로그인 company
POST    "/api/v1/auth/local/signup/user"    로컬 회원가입
POST    "/api/v1/auth/local/signup/company" 로컬 회원가입
GET     "/api/v1/auth/google"               구글 회원가입, 로그인
GET     "/api/v1/auth/logout"               로그아웃
```

## RESUME APIS
```
[NOT YET] POST    "/api/v1/resume/video"          비디오 생성하기

[NOT YET] POST    "/api/v1/resume/pdf"            pdf 생성하기
[NOT YET] POST    "/api/v1/resume/avatar"         avatar 생성하기

GET     "/api/v1/resume"                          내 resume 목록 가져오기
POST    "/api/v1/resume"                          resume 생성하기

GET     "/api/v1/resume/public"                   공개한 resume 목록 가져오기

GET     "/api/v1/resume/:id"                      resume 검색하기
PATCH   "/api/v1/resume/:id"                      " 수정하기
DELETE  "/api/v1/resume/:id"                      " 삭제하기 

PATCH   "/api/v1/resume/:id/info"                 resume 수정하기
DELETE  "/api/v1/resume/:id/info"                 resume 삭제하기

PATCH   "/api/v1/resume/:id/education"            education 수정하기
DELETE  "/api/v1/resume/:id/education"            education 삭제하기

PATCH   "/api/v1/resume/:id/career"                 career 수정하기
DELETE  "/api/v1/resume/:id/career"                 career 삭제하기

PATCH   "/api/v1/resume/:id/activity"               activity 수정하기
DELETE  "/api/v1/resume/:id/activity"               activity 삭제하기

PATCH   "/api/v1/resume/:id/award"                  award 수정하기
DELETE  "/api/v1/resume/:id/award"                  award 삭제하기

PATCH   "/api/v1/resume/:id/my-video"               my-video 수정하기
DELETE  "/api/v1/resume/:id/my-video"               my-video 삭제하기

PATCH   "/api/v1/resume/:id/helper-video"           helper-video 수정하기
DELETE  "/api/v1/resume/:id/helper-video"           helper-video 삭제하기

PATCH   "/api/v1/resume/:id/preference"             preference 수정하기
DELETE  "/api/v1/resume/:id/preference"             preference 삭제하기

PATCH   "/api/v1/resume/:id/preference-job"         preference-job= 수정하기
DELETE  "/api/v1/resume/:id/preference-job"         preference-job 삭제하기

PATCH   "/api/v1/resume/:id/preference-location"    preference-location 수정하기
DELETE  "/api/v1/resume/:id/preference-location"    preference-location 삭제하기
```

## USER APIS

```
GET     "/api/v1/user/profile"
PATCH   "/api/v1/user/profile"

GET     "/api/v1/user/:id"
```
------

<br>

# AUTH

## Company 로컬 회원가입 POST  "/api/v1/auth/local/signup/company"

__Request__
```
method: POST,
url: "/api/v1/auth/local/signup/company",
body: {
    "email": "123@naver.com",
    "password": "password123",
    "passwordConfirm": "password123",
    "name": "네이버"
}
```

__Response__
```
// 200 OK

{
    "company": {
        "id": 4,
        "name": "naver",
        "email": "test622@gmail.com",
        "created_at": "2022-05-10T21:07:19.028Z",
        "updated_at": "2022-05-10T21:07:19.028Z"
    }
}
```

<br>

## 로그아웃 GET  "/api/v1/auth/logout"

__Request__
```
method: GET,
url: "/api/v1/auth/local/logout",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Response__
```
// redirect to home
```

<br>

# USER

## 프로필 데이터 받기 GET "/api/v1/user/profile"  

__Request__
```
method: GET,
url: "/api/v1/user/profile",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Response__
```
// 200 OK

{
    "user": {
        "id": 15,
        "email": "test622@gmail.com",
        "user_meta": {
            "id": 14,
            "type": "seeker",
            "is_verified": 0
        },
        "profile": {
            "id": 14,
            "name": "heal",
            "address": "seoul",
            "birthday": "0000-00-00 00:00:00.000000"
        }
    }
}
```

<br>

-----

## 프로필 데이터 받기 PATCH "/api/v1/user/profile"  

__Request__
```
method: PATCH,
url: "/api/v1/user/profile",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
},
body: {
    "name": "heal",
    "address": "seoul~",
    "birthday": "1917"
}
```

__Parameter__
```
// body
profile.name: String && Optional
profile.address: String && Optional
profile.birthday: String && Optional
```

__Response__
```
// SUCCESS

204 No Content
```
<br>

-----


## 특정 유저 정보 받기 GET "/api/v1/user/:id"  

__Request__
```
method: GET,
url: "/api/v1/user/:id",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
// query
id: String && Required
```

__Response__
```
// SUCCESS

200 OK

{
    "user": {
        "id": 14,
        "email": "test0504@abc.net",
        "created_at": "2022-05-04T02:23:31.959Z",
        "updated_at": "2022-05-04T02:23:31.959Z"
    }
}
```
<br>

-----

# RESUME

##  내 video 생성하기 POST "/api/v1/resume/video"  

__Request__
```
method: POST,
url: "/api/v1/user/:id",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
// query
id: String && Required
```

__Response__
```
// SUCCESS

200 OK

{
    "user": {
        "id": 14,
        "email": "test0504@abc.net",
        "created_at": "2022-05-04T02:23:31.959Z",
        "updated_at": "2022-05-04T02:23:31.959Z"
    }
}
```
<br>

-----

## [NOT YET] PDF 올리기  PATCH "/api/v1/resume/pdf"

__Request__
```
method: PATCH,
url: "/api/v1/resume/pdf",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
// file
file: Required
```

__Response__
```
// SUCCESS
204 No Content
```
<br>

-----
## [NOT YET] avatar 생서하기 POST "/api/v1/resume/avatar"

__Request__
```
method: POST,
url: "/api/v1/resume/avatar",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
```

__Response__
```
// SUCCESS
204 No Content
```
<br>

-----

## 내 resume 목록 가져오기  GET "/api/v1/resume"

__Request__
```
method: GET,
url: "/api/v1/resume/pdf",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
```

__Response__
```
// SUCCESS

{
    "resumes": [
        {
            "id": 1,
            "title": "title5",
            "content": "content1",
            "is_public": 1,
            "created_at": "2022-05-10T13:56:19.623Z",
            "updated_at": "2022-05-10T13:56:19.623Z",
            "user_id": 30
        },
        {
            "id": 3,
            "title": "title6",
            "content": "content1",
            "is_public": 1,
            "created_at": "2022-05-10T13:58:48.763Z",
            "updated_at": "2022-05-10T13:58:48.763Z",
            "user_id": 30
        },
        {
            "id": 6,
            "title": "title7",
            "content": "content1",
            "is_public": 1,
            "created_at": "2022-05-10T14:00:56.981Z",
            "updated_at": "2022-05-10T14:00:56.981Z",
            "user_id": 30
        },
        {
            "id": 7,
            "title": "title8",
            "content": "content1",
            "is_public": 1,
            "created_at": "2022-05-10T14:01:44.772Z",
            "updated_at": "2022-05-10T14:01:44.772Z",
            "user_id": 30
        },
        {
            "id": 13,
            "title": "title9",
            "content": "content1",
            "is_public": 1,
            "created_at": "2022-05-10T14:06:20.012Z",
            "updated_at": "2022-05-10T14:06:20.012Z",
            "user_id": 30
        },
        {
            "id": 15,
            "title": "title10",
            "content": "content1",
            "is_public": 1,
            "created_at": "2022-05-10T14:06:48.522Z",
            "updated_at": "2022-05-10T14:06:48.522Z",
            "user_id": 30
        },
        {
            "id": 17,
            "title": "title11",
            "content": "content1",
            "is_public": 1,
            "created_at": "2022-05-10T14:07:38.428Z",
            "updated_at": "2022-05-10T14:07:38.428Z",
            "user_id": 30
        }
    ]
}
```
<br>

-----

## resume 만들기  POST "/api/v1/resume"

__Request__
```
method: POST,
url: "/api/v1/resume",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
},
body: {

    // !Required
    "resume": {     
        "title": "title10",
        "content": "content1",
        "is_public": true
    },

    // !Required
    "resumeInfo":{      
        "name": "name1",
        "birthday": "1111",
        "phone_number": "12312341234",
        "email": "123@gmail.com",
        "sigungu": "seoul",
        "disability_level": 1,
        "disability_type": 1,
        "sex": "남"
    },
    "educations": [{    // Optional
        "type": "11",
        "school_name": "11",
        "graduation_year": "2021",
        "admission_year": "2020",
        "is_graduated": true,
        "major": "economics",
        "credit": "10",
        "total_credit": "111"
    }],
    "careers": [    // Optional
        {
            "company": "naver",
            "department": "dev",
            "position": "dev",
            "task": "work",
            "joined_at": "time"
        }
    ],
    "activities": [    // Optional
        {
            "organization": "seolul",
            "description": "This is ~"
        }
    ],
    "trainings": [    // Optional
        {
            "name": "name1",
            "institute": "institute1",
            "content": "content",
            "started_at": "time",
            "finished_at": "time"
        }
    ],
    "awards": [    // Optional
        {
            "institute": "institute1",
            "started_at": "time",
            "finished_at": "time"
        }
    ],
    "certificates": [    // Optional
        {
            "name": "name1",
            "institute": "institute1",
            "acquisition_at": "2022"
        }
    ],
    "portfolio":    // Optional
        {"url": "www.naver.com"},
    "introductions": [    // Optional
        {
            "title": "title1",
            "content": "content1"
        }
    ],

    // !Required
    "myVideo": {
        "url": "videoURL"
    },
    "helperVideo": {    // Optional
        "url": "videoURL"
    },
    "preference": {    // Optional
        "employ_type": 1,
        "salary": 1234,
        "preferenceLocations": [
            {
                "sido": "seoul",
                "sigungu": "seoul"
            }
        ],
        "preferenceJobs": [{
            "name": "jobname"
        }]
    }
}
```

__Parameter__
```
request body 참고.
```

__Response__
```
// SUCCESS
// 204 No Content
```
<br>

-----

## 공개 Resume 목록보기  GET "/api/v1/resume/public?"

__Request__
```
method: GET,
url: "/api/v1/resume/public",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
// query
start: Number && Required
limit: Number && Required
```

__Response__
```
// SUCCESS
200 OK

{
    "resumes": [
        {
            "id": 1,
            "title": "title5",
            "content": "content1",
            "is_public": 1,
            "created_at": "2022-05-10T13:56:19.623Z",
            "updated_at": "2022-05-10T13:56:19.623Z",
            "user_id": 30
        },
        {
            "id": 3,
            "title": "title6",
            "content": "content1",
            "is_public": 1,
            "created_at": "2022-05-10T13:58:48.763Z",
            "updated_at": "2022-05-10T13:58:48.763Z",
            "user_id": 30
        }
    ]
}
```
<br>

-----

## resume ID로 검색하기  GET "/api/v1/resume/:id"

__Request__
```
method: GET,
url: "/api/v1/resume/:id",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
// Path Variables
id: Number && Required
```

__Response__
```
// SUCCESS

200 OK

{
    "resume": {
        "id": 7,
        "title": "title8",
        "content": "content1",
        "resume_info": {
            "id": 6,
            "sex": "남",
            "name": "name1",
            "sido": null,
            "email": "123@gmail.com",
            "sigungu": "seoul",
            "birthday": "0000-00-00 00:00:00.000000",
            "phone_number": "12312341234",
            "disability_type": "1",
            "disability_level": 1
        },
        "educations": [
            {
                "id": 6,
                "type": "11",
                "school_name": "11"
            }
        ],
        "careers": [
            {
                "id": 5,
                "company": "naver",
                "department": "dev"
            }
        ],
        "activities": [
            {
                "id": 4,
                "description": "This is ~",
                "organization": "seolul"
            }
        ],
        "awards": [
            {
                "id": 1,
                "institute": "institute1",
                "started_at": "0000-00-00 00:00:00.000000"
            }
        ],
        "my_video": {
            "id": 4,
            "url": "videoURL"
        },
        "helper_video": null,
        "preference": null,
        "trainings": [
            {
                "id": 2,
                "name": "name1",
                "content": "content",
                "institute": "institute1",
                "started_at": "0000-00-00 00:00:00.000000",
                "finished_at": "0000-00-00 00:00:00.000000"
            }
        ],
        "certificates": [
            {
                "id": 4,
                "name": "name1",
                "institute": "institute1",
                "acquisition_at": "0000-00-00 00:00:00.000000"
            }
        ],
        "portfolio": null,
        "introductions": null
    }
}
```
<br>

-----

## resume 수정하기  PATCH "/api/v1/resume/:id"

__Request__
```
method: PATCH,
url: "/api/v1/resume/:id",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
},
body: {
    "resume": {     // Optional
        "title": "title10",
        "content": "content1",
        "is_public": true
    },
    "resumeInfo":{      // Optional
        "name": "name1",
        "birthday": "1111",
        "phone_number": "12312341234",
        "email": "123@gmail.com",
        "sigungu": "seoul",
        "disability_level": 1,
        "disability_type": 1,
        "sex": "남"
    },
    "educations": [{    // Optional
        "type": "11",
        "school_name": "11",
        "graduation_year": "2021",
        "admission_year": "2020",
        "is_graduated": true,
        "major": "economics",
        "credit": "10",
        "total_credit": "111"
    }],
    "careers": [    // Optional
        {
            "company": "naver",
            "department": "dev",
            "position": "dev",
            "task": "work",
            "joined_at": "time"
        }
    ],
    "activities": [    // Optional
        {
            "organization": "seolul",
            "description": "This is ~"
        }
    ],
    "trainings": [    // Optional
        {
            "name": "name1",
            "institute": "institute1",
            "content": "content",
            "started_at": "time",
            "finished_at": "time"
        }
    ],
    "awards": [    // Optional
        {
            "institute": "institute1",
            "started_at": "time",
            "finished_at": "time"
        }
    ],
    "certificates": [    // Optional
        {
            "name": "name1",
            "institute": "institute1",
            "acquisition_at": "2022"
        }
    ],
    "portfolio":    // Optional
        {"url": "www.naver.com"},
    "introductions": [    // Optional
        {
            "title": "title1",
            "content": "content1"
        }
    ],
    "myVideo": {        // Optional
        "url": "videoURL"
    },
    "helperVideo": {    // Optional
        "url": "videoURL"
    },
    "preference": {    // Optional
        "employ_type": 1,
        "salary": 1234,
        "preferenceLocations": [
            {
                "sido": "seoul",
                "sigungu": "seoul"
            }
        ],
        "preferenceJobs": [{
            "name": "jobname"
        }]
    }
}
```

__Parameter__
```
// Path Variable
id: Number && Required

// Body
Request 참고. 모두 옵셔널
```

__Response__
```
// SUCCESS
// 204 No Content
```
<br>

-----


## resume 삭제하기  DELETE "/api/v1/resume/:id"

__Request__
```
method: DELETE,
url: "/api/v1/resume/:id",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
```

__Response__
```
// SUCCESS
204 No Content
```
<br>

-----

## resume info 수정하기  PATCH "/api/v1/resume/:id/info"

__Request__
```
method: PATCH,
url: "/api/v1/resume/:id/info",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
},
body: {
    "resumeInfo":{
        "name": "name1",                // Optional
        "birthday": "1111",             // Optional
        "phone_number": "12312341234",  // Optional
        "email": "123@gmail.com",       // Optional
        "sigungu": "seoul",             // Optional
        "disability_level": 1,          // Optional
        "disability_type": 1,           // Optional
        "sex": "남"                      // Optional
    }
}
```

__Parameter__
```
request body 참고.
```

__Response__
```
// SUCCESS

204 No Content
```
<br>

-----

## resume.resume_info 삭제하기  DELETE "/api/v1/resume/:id/info"

__Request__
```
method: DELETE,
url: "/api/v1/resume/:id/info",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
// Path Variable
id: Number && Required
```

__Response__
```
// SUCCESS

204 No Content
```
<br>

-----

## resume.educations 수정하기  PATCH  "/api/v1/resume/:id/education"

__Request__
```
method: PATCH,
url: "/api/v1/resume/:id/education",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
},
body: {
    "education": {
        "type": "11",               // Optional
        "school_name": "11",        // Optional
        "graduation_year": "2021",  // Optional
        "admission_year": "2020",   // Optional
        "is_graduated": true,       // Optional
        "major": "economics",       // Optional
        "credit": "10",             // Optional
        "total_credit": "111"       // Optional
    }
}
```

__Parameter__
```
// Path Variable
id: Number && Required

// Body
Request 참고
```

__Response__
```
// SUCCESS
204 No Content
```
<br>

-----

## education 삭제하기  DELETE "/api/v1/resume/:id/education"

__Request__
```
method: DELETE,
url: "/api/v1/resume/:id/education",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
// Path Variable
id: Number && Required
```

__Response__
```
// SUCCESS

204 No Content
```
<br>

-----

## career 수정하기  PATCH "/api/v1/resume/:id/career"

__Request__
```
method: PATCH,
url: "/api/v1/resume/:id/career",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
},
body: {
    "career":
        {
            "company": "naver",     // Optional
            "department": "dev",    // Optional
            "position": "dev",      // Optional
            "task": "work",         // Optional
            "joined_at": "time"     // Optional
        }
}
```

__Parameter__
```
request body 참고.
```

__Response__
```
// SUCCESS
204 No Content
```
<br>

-----

## career 삭제하기  DELETE "/api/v1/resume/:id/career"

__Request__
```
method: DELETE,
url: "/api/v1/resume/:id/career",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
// Path Variable
id: Number && Required
```

__Response__
```
// SUCCESS

204 No Content
```
<br>

-----

## activity 삭제하기  PATCH   "/api/v1/resume/:id/activity"

__Request__
```
method: PATCH,
url: "/api/v1/resume/:id/activity",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
},
body: {
    "activity": 
        {
            "organization": "seolul",
            "description": "This is ~"
        }
}
```

__Parameter__
```
// Path Variable
id: Number && Required
```

__Response__
```
// SUCCESS
204 No Content
```
<br>

-----

## activity 삭제하기  DELETE "/api/v1/resume/:id/activity"

__Request__
```
method: DELETE,
url: "/api/v1/resume/:id/activity",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
// Path Variable
id: Number && Required
```

__Response__
```
// SUCCESS

204 No Content
```
<br>

-----

## award 수정하기.  PATCH   "/api/v1/resume/:id/award"

__Request__
```
method: PATCH,
url: "/api/v1/resume/:id/award",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
},
body: {
    "activity": 
        {
            "organization": "seolul",       // Optional
            "description": "This is ~"      // Optional
        }
}
```

__Parameter__
```
// Path Variable
id: Number && Required

// body
request body 참고
```

__Response__
```
// SUCCESS
204 No Content
```
<br>

-----

## award 삭제하기  DELETE  "/api/v1/resume/:id/award"

__Request__
```
method: DELETE,
url: "/api/v1/resume/:id/award",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
// Path Variable
id: Number && Required
```

__Response__
```
// SUCCESS

204 No Content
```
<br>

-----

## my-video 삭제  PATCH   "/api/v1/resume/:id/my-video"

__Request__
```
method: PATCH,
url: "/api/v1/resume/:id/my-video",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
},
body: {
    "myVideo": {
        "url": "videoURL"
    }
}
```

__Parameter__
```
// Path Variable
id: Number && Required
```

__Response__
```
// SUCCESS
204 No Content
```
<br>

-----

## my-video 삭제하기 DELETE  "/api/v1/resume/:id/my-video"

__Request__
```
method: DELETE,
url: "/api/v1/resume/:id/my-video",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
// Path Variable
id: Number && Required
```

__Response__
```
// SUCCESS

204 No Content
```
<br>

-----

## helper-video 수정하기  PATCH   "/api/v1/resume/:id/helper-video"

__Request__
```
method: PATCH,
url: "/api/v1/resume/:id/helper-video",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
},
body: {
    "helperVideo": {
        "url": "videoURL"
    }
}
```

__Parameter__
```
// Path Variable
id: Number && Required

// body:
request body 참조.
```

__Response__
```
// SUCCESS
204 No Content
```
<br>

-----

## helper-video 삭제하기  DELETE  "/api/v1/resume/:id/helper-video"

__Request__
```
method: DELETE,
url: "/api/v1/resume/:id/helper-video",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
// Path Variable
id: Number && Required
```

__Response__
```
// SUCCESS

204 No Content
```
<br>

-----

## preference 수정하기  PATCH   "/api/v1/resume/:id/preference"

__Request__
```
method: PATCH,
url: "/api/v1/resume/:id/preference",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
},
body: {
    "preference": {
        "employ_type": 1,   // Optional
        "salary": 1234      // Optional
    }
}
```

__Parameter__
```
// Path Variable
id: Number && Required

// body
request body 참조.
```

__Response__
```
// SUCCESS
204 No Content
```
<br>

-----

## preference 삭제하기  DELETE  "/api/v1/resume/:id/preference"

__Request__
```
method: DELETE,
url: "/api/v1/resume/:id/preference",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
// Path Variable
id: Number && Required
```

__Response__
```
// SUCCESS

204 No Content
```
<br>

-----

## preference-job 삭제하기  PATCH   "/api/v1/resume/:id/preference-job"

__Request__
```
method: PATCH,
url: "/api/v1/resume/:id/preference-job",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
},
body: {
    "preferenceJob": {
        "name": "jobname"
    }
}
```

__Parameter__
```
// Path Variable
id: Number && Required

// body
request body 참조.
```

__Response__
```
// SUCCESS
204 No Content
```
<br>

-----

## preference 삭제하기  DELETE  "/api/v1/resume/:id/preference-job"

__Request__
```
method: DELETE,
url: "/api/v1/resume/:id/preference-job",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
}
```

__Parameter__
```
// Path Variable
id: Number && Required
```

__Response__
```
// SUCCESS

204 No Content
```
<br>

-----

## preference-location 수정하기  PATCH   "/api/v1/resume/:id/preference-location"

__Request__
```
method: PATCH,
url: "/api/v1/resume/:id/preference-location",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
},
body: {
    "preferenceLocation":
        {
            "sido": "seoul",
            "sigungu": "seoul"
        }
}
```

__Parameter__
```
// Path Variable
id: Number && Required

// body
Request body 참조
```

__Response__
```
// SUCCESS
204 No Content
```
<br>

-----

## preference-location 삭제하기  DELETE  "/api/v1/resume/:id/preference-location"

__Request__
```
method: DELETE,
url: "/api/v1/resume/:id/preference-location",
headers: { // 로그인 쿠키
    "Cookie": "connect.sid=s%3A2m27fFbBIif8KguiLfA9JGE_MWnTiHI7.hZ49ZEi%2F00X1DLQwaz%2F40OKhqEvbOuhctztINv17Z9c"
},
body: {
    "preferenceLocation":
        {
            "sido": "seoul",
            "sigungu": "seoul"
        }
}
```

__Parameter__
```
// Path Variable
id: Number && Required

// body
Request body 참조.
```

__Response__
```
// SUCCESS

204 No Content
```
<br>

-----