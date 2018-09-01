
 ## FruitSchool_Server API 
 
 ### index

1. 도감
    - 도감 카테고리 목록 조회
    - 도감 카테고리에 대한 리스트 조회
    - 도감 상세정보 
    - 도감 검색

2. 커뮤니티
    - 게시글 상세정보
    - 게시글 등록 
    - 게시글 수정 
    - 게시글 삭제
    - 댓글 등록 
    - 댓글 수정 
    - 댓글 삭제 

3. 마이페이지
    - 프로필 
    - 작성글 확인 (커뮤니티_posts) 
    - 북마크(도감_books) 
    - 좋아요한 글 (커뮤니티_posts) 

  
4. 푸시 알람

---

### 1. 도감 


| 기능 | HTTP 메소드 | HTTP URL & BODY | 
|:---:|:---:|:---:|
| 도감 카테고리 목록 조회 | GET  | (서버ip)/books |
| 도감 카테고리에 대한 리스트 | GET  | (서버ip)/books/:category |
| 도감 상세정보 조회 | GET  | (서버ip)/books/:id |

###  1-1. 도감 카테고리 목록 조회
도감 카테고리 목록 반환
ex. 달콤한, 새콤한, .. 

#### Sub URI
/books

#### HTTP Method
GET 

#### Request Sample
GET (서버 ip)/books

#### Response
> Type: JSON <br> 
> Seccess Status Code: 200
json 객체

#### Response Sample

--- 

### 1-2. 도감 카테고리에 대한 리스트 조회
카테고리에 맞는 도감 리스트 반환
ex. 

#### Sub URI
/books/:category

#### HTTP Method
GET 

#### Request Parameter
정렬 기준,. .. 

#### Request Sample
GET (서버 ip)/books/:category

#### Response
> Type: JSON <br>
> Seccess Status Code: 200
json 객체

#### Response Sample

--- 

### 1-3. 도감 상세정보 
도감 상세내용 반환
ex. 

#### Sub URI
/books/:id

#### HTTP Method
GET 

#### Request Parameter
정렬 기준,. .. 

#### Request Sample
GET (서버 ip)/books/:id

#### Response
> Type: JSON  <br>
> Seccess Status Code: 200
json 객체

#### Response Sample

--- 

### 1-4. 도감 검색
도감 검색


#### Sub URI
/books/search?q=망고

#### HTTP Method
GET 

#### Request Parameter
| name | type | 비고 |
|:---:|:---:|:---:|
| q | text | 검색 |

#### Request Sample
GET (서버 ip)/books/search?q=망고

#### Response
> Type: JSON  <br>
> Seccess Status Code: 200
json 객체

#### Response Sample

---

### 2.posts (커뮤니티) 


| 기능 | HTTP 메소드 | HTTP URL | 
|:---:|:---:|:---:|
| 게시글 리스트 조회 | GET  | (서버ip)/posts |
| 게시글 상세 조회 | GET  | (서버ip)/posts/:id |
| 게시글 등록 | POST  | (서버ip)/books |
| 게시글 수정 | PUT | (서버ip)/books/:id { ... }|
| 게시글 삭제 | DELETE | (서버ip)/books/:id { ... } |



### 2-1. 게시글 리스트 조회
날짜 시간 정렬된 게시글 리스트 반환 ( 가장 최근의 게시글 리스트 반환) 
ex. 

#### Sub URI
/posts

#### HTTP Method
GET 

#### Request Parameter
정렬 기준,. .. 

#### Request Sample
GET (서버 ip)/posts

#### Response
> Type: JSON <br>
> Seccess Status Code: 200
json 객체

#### Response Sample


--- 

### 2-2. 게시글 상세 조회
게시글 상세보기.
ex. 

#### Sub URI
/posts/:id

#### HTTP Method
GET 

#### Request Parameter
| name | type | 비고 |
|:---:|:---:|:---:|
| id | int  |  |

#### Request Sample
GET (서버 ip)/posts/5a54c286e8a71d136fb5378e

#### Response
> Type: JSON  <br>
> Seccess Status Code: 200


#### Response Sample

---

### 2-3. 게시글 등록
게시글 등록
ex. 

#### Sub URI
/posts/

#### HTTP Method
POST 

#### Request Sample
POST (서버 ip)/posts

JSON
<pre>
<code>
{
 
}
</code>
</pre>

#### Response
> Type: JSON <br>
> Seccess Status Code: 201 

#### Response Sample

---


### 2-4. 게시글 수정
게시글 수정 
ex. 

#### Sub URI
/posts/:id

#### HTTP Method
PUT

#### Request Parameter
| name | type | 비고 |
|:---:|:---:|:---:|
| id | int  | 수정할 posts 고유 id |

#### Request Sample
PUT (서버 ip)/posts/5a54c286e8a71d136fb5378e

<pre>
<code>
{

}
</code>
</pre>
#### Response
> Type: JSON <br>
> Seccess Status Code: 200


#### Response Sample

---

### 2-5. 게시글 삭제 
게시글 삭제
ex. 

#### Sub URI
/posts/:id

#### HTTP Method
DELETE

#### Request Parameter
| name | type | 비고 |
|:---:|:---:|:---:|
| id | int  | 삭제할 posts 고유 id |

#### Request Sample
DEELETE (서버 ip)/posts/5a54c286e8a71d136fb5378e

#### Response
> Type: JSON <br>
> Seccess Status Code: 200


#### Response Sample


