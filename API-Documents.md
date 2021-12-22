# User

## Login general

POST /user/login/general

### parameters

- Body
    
    
    | email | string | 사용자 이메일 |
    | --- | --- | --- |
    | password | string | 사용자 비밀번호 |

### response

| 200 | 로그인 성공 |
| --- | --- |
| 401 | 로그인 실패 |
| 500 | 에러 |
- 200
    
    ```json
    {
        "message": "OK",
    		"data": {
    			"user_id":1,
    			"username":"name",
    			"email":"user@book.com"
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
    

## Login social

POST /user/login/social

### parameters

- Body
    
    
    | email | string | 사용자 이메일 |
    | --- | --- | --- |
    | social | string | 사용자 소셜 종류 |

### response

| 200 | 로그인 성공 |
| --- | --- |
| 401 | 로그인 실패 |
| 500 | 에러 |
- 200
    
    ```json
    {
        "message": "OK",
    		"data": {
    			"user_id":1,
    			"username":"name",
    			"email":"user@book.com"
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

POST /user/logout

### response

| 200 | 로그아웃 성공 |
| --- | --- |
| 500 | 에러 |
- 200
    
    ```json
    {
       "message": "OK",
    }
    ```
    
- 500
    
    ```json
    {
    	"message": "Server Error"
    }
    ```
    

## signup general

POST /user/signup/general

### Parameters

- Body
    
    
    | email | string | 사용자 이메일 |
    | --- | --- | --- |
    | username | string | 사용자 닉네임 |
    | password | stirng | 사용자 비밀번호 |

### Responses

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
    

## signup social

POST /user/signup/social

### Parameters

- Body
    
    
    | email | string | 사용자 이메일 |
    | --- | --- | --- |
    | username | string | 사용자 닉네임 |
    | social | stirng | 사용자 소셜 종류 |

### Responses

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

POST /user/password/check

### Parameters

- Body
    
    
    | password | string | 사용자 비밀번호 |
    | --- | --- | --- |

### Responses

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

PATCH /user/password/new

### Parameters

- Body
    
    
    | password | string | 새 비밀번호 |
    | --- | --- | --- |

### Responses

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

POST /user/withdrawal

### Parameters

- Body
    
    
    | password | string | 사용자 비밀번호 |
    | --- | --- | --- |

### Responses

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
    

## Duplicated Email Check

POST /user/email/check

### Parameters

- Body
    
    
    | email | string | 유저가 사용하려는 이메일 |
    | --- | --- | --- |

### Responses

- 200
    
    ```json
    {
    	"message": "OK"
    }
    ```
    
- 409
    
    ```json
    {
    	"message": "Duplicated Email"
    }
    ```
    
- 500
    
    ```json
    {
    	"message": "Server Error"
    }
    ```
    

## Social Check

POST /user/social/check

### Parameters

### Responses

- 200
    
    ```json
    {
    	"message": "OK"
    }
    ```
    
- 403
    
    ```json
    {
    	"message": "Social"
    }
    ```
    
- 500
    
    ```json
    {
    	"message": "General"
    }
    ```
    

# book

## Book list

GET /book

### responses

- 200
    
    ```json
    {
    	"message":"OK",
    	"data":{
    		"book_list":[
    			{
    				"book_id":"12",
    				"title":"미움받을 용기",
    				"thumbnail":"https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F1467038",
    				"contents":"뭐라뭐라 이런 책이다",
    				"isbn":"3245 2364345",
    				"published_at":"2020-12-12",
    				"publisher":"출판사",
    				"url":"https://search.daum.net/search?w=bookpage&bookId=1467038&q=%EB%AF%B8%EC%9B%80%EB%B0%9B%EC%9D%84+%EC%9A%A9%EA%B8%B0"
    			},
    			{
    				"book_id":"1",
    				"title":"가스펠의 천국 여행기2",
    				"thumbnail":"https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F1467039",
    				"contents":"뭐라뭐라 이런 책이다",
    				"isbn":"3245 2364345",
    				"published_at":"2020-12-12",
    				"publisher":"출판사",
    				"url":"https://search.daum.net/search?w=bookpage&bookId=1467038&q=%EB%AF%B8%EC%9B%80%EB%B0%9B%EC%9D%84+%EC%9A%A9%EA%B8%B0"
    			},
    			{
    				"book_id":"123",
    				"title":"미움받을 용기3",
    				"thumbnail":"https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F1467038",
    				"contents":"뭐라뭐라 이런 책이다",
    				"isbn":"3245 2364345",
    				"published_at":"2020-12-12",
    				"publisher":"출판사",
    				"url":"https://search.daum.net/search?w=bookpage&bookId=1467038&q=%EB%AF%B8%EC%9B%80%EB%B0%9B%EC%9D%84+%EC%9A%A9%EA%B8%B0"
    			},
    			{
    				"book_id":"134",
    				"title":"미움받을 용기3",
    				"thumbnail":"https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F1467038",
    				"contents":"뭐라뭐라 이런 책이다",
    				"isbn":"3245 2364345",
    				"published_at":"2020-12-12",
    				"publisher":"출판사",
    				"url":"https://search.daum.net/search?w=bookpage&bookId=1467038&q=%EB%AF%B8%EC%9B%80%EB%B0%9B%EC%9D%84+%EC%9A%A9%EA%B8%B0"
    			},
    			{
    				"book_id":"165",
    				"title":"미움받을 용기3",
    				"thumbnail":"https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F1467038",
    				"contents":"뭐라뭐라 이런 책이다",
    				"isbn":"3245 2364345",
    				"published_at":"2020-12-12",
    				"publisher":"출판사",
    				"url":"https://search.daum.net/search?w=bookpage&bookId=1467038&q=%EB%AF%B8%EC%9B%80%EB%B0%9B%EC%9D%84+%EC%9A%A9%EA%B8%B0"
    			},
    			{
    				"book_id":"76",
    				"title":"미움받을 용기3",
    				"thumbnail":"https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F1467038",
    				"contents":"뭐라뭐라 이런 책이다",
    				"isbn":"3245 2364345",
    				"published_at":"2020-12-12",
    				"publisher":"출판사",
    				"url":"https://search.daum.net/search?w=bookpage&bookId=1467038&q=%EB%AF%B8%EC%9B%80%EB%B0%9B%EC%9D%84+%EC%9A%A9%EA%B8%B0"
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

### Responses

- 200
    
    ```json
    {
    	"message":"OK",
    	"data":{
    		"book_data":{
    			"title":"미움받을 용기",
    			"thumbnail":"https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F1467038",
    		},
    		"review_list":[
    			{
    				"page":"123",
    				"reviews": [
    					{
    						"review_id":"1",
    						"created_at":"2021-12-23 00:23:22",
    						"review":"사라지지 같이 아니한 하였으며, 피에 품었기 방황하였으며, 이상 우리 운다. 아니한 온갖 너의 이성은 듣는다. 같으며, 인생을 인간의 그러므로 열락의 우리 가장 간에 피다. 넣는 황금시대를 천자만홍이 얼마나 주는 기관과 눈에 산야에 교향악이다. 타오르고 그것은 품으며, 새 피가 바로 있는가?"
    					}, 
    					{
    						"review_id":"10",
    						"created_at":"2021-12-24 00:23:22",
    						"review":"청춘은 기쁘며, 곳으로 그들은 노년에게서 귀는 따뜻한 우리 있으랴? 힘차게 그러므로 그러므로 얼마나 황금시대다. 사랑의 위하여서, 얼마나 스며들어 뼈 우리 위하여 인간에 봄날의 때문이다. 투명하되 되려니와, 같으며, 하였으며, 보이는 얼음에 꾸며 동력은 인류의 것이다."
    					}
    				]
    			},
    			{
    				"page":"133",
    				"reviews": [
    					{
    						"review_id":"100",
    						"created_at":"2021-12-23 00:23:22",
    						"review":"사라지지 같이 아니한 하였으며, 피에 품었기 방황하였으며, 이상 우리 운다. 아니한 온갖 너의 이성은 듣는다. 같으며, 인생을 인간의 그러므로 열락의 우리 가장 간에 피다. 넣는 황금시대를 천자만홍이 얼마나 주는 기관과 눈에 산야에 교향악이다. 타오르고 그것은 품으며, 새 피가 바로 있는가?"
    					}, 
    					{
    						"review_id":"123",
    						"created_at":"2021-12-24 00:23:22",
    						"review":"청춘은 기쁘며, 곳으로 그들은 노년에게서 귀는 따뜻한 우리 있으랴? 힘차게 그러므로 그러므로 얼마나 황금시대다. 사랑의 위하여서, 얼마나 스며들어 뼈 우리 위하여 인간에 봄날의 때문이다. 투명하되 되려니와, 같으며, 하였으며, 보이는 얼음에 꾸며 동력은 인류의 것이다."
    					}
    				]
    			},
    			{
    				"page":"1",
    				"reviews": [
    					{
    						"review_id":"1000",
    						"created_at":"2021-12-23 00:23:22",
    						"review":"사라지지 같이 아니한 하였으며, 피에 품었기 방황하였으며, 이상 우리 운다. 아니한 온갖 너의 이성은 듣는다. 같으며, 인생을 인간의 그러므로 열락의 우리 가장 간에 피다. 넣는 황금시대를 천자만홍이 얼마나 주는 기관과 눈에 산야에 교향악이다. 타오르고 그것은 품으며, 새 피가 바로 있는가?"
    					}, 
    					{
    						"review_id":"1203",
    						"created_at":"2021-12-24 00:23:22",
    						"review":"청춘은 기쁘며, 곳으로 그들은 노년에게서 귀는 따뜻한 우리 있으랴? 힘차게 그러므로 그러므로 얼마나 황금시대다. 사랑의 위하여서, 얼마나 스며들어 뼈 우리 위하여 인간에 봄날의 때문이다. 투명하되 되려니와, 같으며, 하였으며, 보이는 얼음에 꾸며 동력은 인류의 것이다."
    					}
    				]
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

POST /book/new

### Parameters

- body
    
    
    | title | string | 책 제목 |
    | --- | --- | --- |
    | contents | string | 책 소개 |
    | isbn | string | isbn |
    | thumbnail | string | 책 표지 |
    | author | string | 저자 이름 |
    | published_at | string | 출판일 |
    | publisher | string | 출판사 |
    | url | string |  도서 상세 |
    | review | string | 감상 본문 |
    | page | int | 감상 작성할 페이지 |

### Responses

- 200
    
    ```json
    {
    	"message":"OK",
    	"data":{
    		"book_id":234,
    		"review_id":34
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

PATCH /book/edit

### Parameters

- body
    
    
    | review_id | int | 리뷰 id 값 |
    | --- | --- | --- |
    | review | string | 수정된 감상 |

### Responses

- 200
    
    ```json
    {
    	"message":"OK",
    	"data": {
    		"review_id":3
    	}
    }
    ```
    
- 500
    
    ```json
    {
    	"message": "Server Error"
    }
    ```
    

## Remove review

POST /book/remove/:review_id

### Responses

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