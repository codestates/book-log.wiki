# User

## Login

POST user/login

## parameters

### Body

| param | type | detail |
| --- | --- | --- |
| email | string | 사용자 이메일 |
| password | string | 사용자 비밀번호 |

### response

| status | data | detail |
| --- | --- | --- |
| 200 |  | 로그인 성공 |
| 401 |  | 로그인 실패 |
| 500 |  | 에러 |
- 200
    
    ```json
    {
        "message": "OK", //default message
    		"data": {
    			"accessToken": "djklsnlKFNLDdfh"
    		} 
    }
    ```
    
- 401
    
    ```json
    {
    	"message": "Invalid user or Wrong password"
    }
    ```
    
- 500
    
    ```json
    {
    	"message": "Server Error"
    }
    ```
    

## Logout

POST user/logout

## parameters

### response

| status | data | detail |
| --- | --- | --- |
| 200 |  | 로그아웃 성공 |
| 500 |  | 에러 |
- 200
    
    ```json
    {
       "message": "OK", //default message
    }
    ```
    
- 500
    
    ```json
    {
    	"message": "Server Error"
    }
    ```
    

## signup

POST user/signup

### Parameters

- Body
    
    
    | email | string | 사용자 이메일 |
    | --- | --- | --- |
    | username | string | 사용자 닉네임 |
    | password | stirng | 사용자 비밀번호 |
- Responses
    - 201
        
        ```json
        {
        	"data":{
        		"userInfo":{
        	    "id":PK,
        	    "username":"username",
        	    "email":"email",
        	    "created_at":"created time"
        		}
        	},
        	"message":"Created"
        }
        ```
        
    - 409
        
        ```json
        {
        	"message": "Conflict",
        }
        ```
        
    - 500
        
        ```json
        {
        	"message": "Server Error"
        }
        ```
        

## Check Password

POST user/password/check

### Parameters

- Body
    
    
    | password | string | 사용자 비밀번호 |
    | --- | --- | --- |
- Responses
    - 200
        
        ```json
        {
        	"message": "OK"
        }
        ```
        
    - 401
        
        ```json
        {
        	"message": "Wrong password"
        }
        ```
        
    - 500
        
        ```json
        {
        	"message": "Server Error"
        }
        ```
        

## Modify Password

PATCH user/password/new

### Parameters

- Body
    
    
    | password | string | 새 비밀번호 |
    | --- | --- | --- |
- Responses
    - 200
        
        ```json
        {
        	"message": "OK"
        }
        ```
        
    - 409
        - 이전 비밀번호와 같을 때
        
        ```json
        {
        	"message": "Same Password"
        }
        ```
        
    - 500
        
        ```json
        {
        	"message": "Server Error"
        }
        ```
        

## user withdrawal

POST user/withdrawal

### Parameters

- Body
    
    
    | password | string | 사용자 비밀번호 |
    | --- | --- | --- |
- Responses
    - 200
        
        ```json
        {
        	"message": "OK"
        }
        ```
        
    - 401
        
        ```json
        {
        	"message": "Wrong password"
        }
        ```
        
    - 500
        
        ```json
        {
        	"message": "Server Error"
        }
        ```
        

# book

## Book list

GET /book

### Parameters

- responses
    - 200
        
        ```json
        {
        	"message":"OK",
        	"data":{
        		"book_list":[
        			{
        				"title":"미움받을 용기",
        				"thumbnail":"https://server.book-log.com....",
        				"contents":"뭐라뭐라 이런 책이다",
        				"isbn":"3245 2364345",
        				"published_at":"2020-12-12",
        				"publisher":"출판사",
        				"url":"https://daum...."
        			},
        			{
        				"title":"미움받을 용기2",
        				"thumbnail":"https://server.book-log.com....",
        				"contents":"뭐라뭐라 이런 책이다",
        				"isbn":"3245 2364345",
        				"published_at":"2020-12-12",
        				"publisher":"출판사",
        				"url":"https://daum...."
        			},
        			{
        				"title":"미움받을 용기3",
        				"thumbnail":"https://server.book-log.com....",
        				"contents":"뭐라뭐라 이런 책이다",
        				"isbn":"3245 2364345",
        				"published_at":"2020-12-12",
        				"publisher":"출판사",
        				"url":"https://daum...."
        			},
        		]
        	}
        }
        ```
        
    - 500
        
        ```json
        {
        	"message": "Server Error"
        }
        ```
        

## Review list

GET /book/:book_id/review

### Parameters

- Responses
    - 200
        
        ```json
        {
        	"message":"OK",
        	"data":{
        		"book_data":{
        			"title":"미움받을 용기",
        			"thumbnail":"https://server.book-log.com....",
        		},
        		"review_list":[
        			{
        				"review_id":"1",
        				"created_at":"2021-12-23 00:23:22",
        				"review":"어쩌고 저쩌고 ㄹㄹㄹ"
        			},
        			{
        				"review_id":"2",
        				"created_at":"2021-12-23 00:23:22",
        				"review":"어쩌고 저쩌고 ㄹㄹㄹ"
        			},
        			{
        				"review_id":"3",
        				"created_at":"2021-12-23 00:23:22",
        				"review":"어쩌고 저쩌고 ㄹㄹㄹ"
        			},
        		]
        	}
        }
        ```
        
    - 500
        
        ```json
        {
        	"message": "Server Error"
        }
        ```
        

## Write Review

POST book/new

### Parameters

- body
    
    
    | title | string | 책 제목 |
    | --- | --- | --- |
    | contents | string | 책 소개 |
    | isbn | string | isbn |
    | thumbnail | string | 책 표지 |
    | published_at | string | 출판일 |
    | publisher | string | 출판사 |
    | url | string |  도서 상세 |
    | review | string | 감상 본문 |
- responses
    - 200
        
        ```json
        {
        	"message":"OK",
        	"data":{
        		"book_id":"234"
        	}
        }
        ```
        
    - 500
        
        ```json
        {
        	"message": "Server Error"
        }
        ```
        

## Modify Review

PATCH /book/new

### Parameters

- body
    
    
    | review_id | int | 리뷰 id 값 |
    | --- | --- | --- |
    | review | string | 수정된 감상 |
- Responses
    - 200
        
        ```json
        {
        	"message":"OK",
        }
        ```
        
    - 500
        
        ```json
        {
        	"message": "Server Error"
        }
        ```
        

## Remove review

DELETE /book/:review_id

### Parameters

- Responses
    - 200
        
        ```json
        {
        	"message":"Deleted",
        }
        ```
        
    - 500
        
        ```json
        {
        	"message": "Server Error"
        }
        ```