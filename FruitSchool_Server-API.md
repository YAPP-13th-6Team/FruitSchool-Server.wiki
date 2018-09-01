
 ## FruitSchool_Server API 
 
 ### index

1. 도감
    - 도감 카테고리 목록 조회
    - 도감 카테고리에 대한 리스트 조회
    - 도감 상세정보 및 리뷰 목록 조회
    - 도감 검색

    - 리뷰 등록
    - 리뷰 수정
    - 리뷰 삭제

2. 커뮤니티
    - 게시글 리스트 조회
    - 게시글 상세 조회 및 댓글 조회

    - 게시글 등록 
    - 게시글 수정 
    - 게시글 삭제

    - 댓글 등록 
    - 댓글 수정 
    - 댓글 삭제 

4. 마이페이지
    - 프로필 조회 
    - 프로필 수정
    - 작성글 조회 (커뮤니티_posts) 
    - 북마크 조회 (도감_books) 
    - 좋아요한 글 조회(커뮤니티_posts) 


---

### 1. 도감 

| 기능 | HTTP 메소드 | HTTP URL & BODY | 
|:---:|:---:|:---:|
| 도감 카테고리 목록 조회 | GET  | (서버ip)/books |
| 도감 카테고리에 대한 리스트 조회| GET  | (서버ip)/books/:category |
| 도감 상세정보 및 리뷰 목록 조회 | GET  | (서버ip)/books/:p_id |
| 도감 검색 | GET  | (서버ip)/books/search?q= |
| 리뷰 등록 | POST  | (서버ip)/books/review    |
| 리뷰 수정 | PUT  | (서버ip)/books/review/:b_id { ... } |
| 리뷰 삭제 | DELETE  | (서버ip)/books/review/:b_id  |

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
/books/:category/:mode

#### HTTP Method
GET 

#### Request Parameter
| name | type | 비고 |
|:---:|:---:|:---:|
| category | text |  |
| mode | int | **정렬기준** <br> 0:알파벳 <br> 1:리뷰 수 |

#### Request Sample
GET (서버 ip)/books/:category

#### Response
> Type: JSON <br>
> Seccess Status Code: 200
json 객체

#### Response Sample

--- 

### 1-3.  도감 상세정보 및 리뷰 목록 조회
도감 상세내용 및 리뷰 목록 반환
ex. 

#### Sub URI
/books/:b_id

#### HTTP Method
GET 

#### Request Sample
GET (서버 ip)/books/:b_id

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
| q | text | 검색 단어 |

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
| 게시글 상세 조회 및 댓글 조회 | GET  | (서버ip)/posts/:p_id |
| 게시글 등록 | POST  | (서버ip)/books |
| 게시글 수정 | PUT | (서버ip)/books/:p_id { ... }|
| 게시글 삭제 | DELETE | (서버ip)/books/:p_id { ... } |
| 댓글 등록 | POST  | (서버ip)/books/comment |
| 댓글 수정 | PUT | (서버ip)/books/comment?c_id= { ... } |
| 댓글 삭제 | DELETE | (서버ip)/books/comment?c_id | 

### 2-1. 게시글 리스트 조회
게시글 리스트 반환 ( 가장 최근의 게시글 리스트 반환 ) 
ex. 

#### Sub URI
/posts/:mode

#### HTTP Method
GET 

#### Request Parameter
| name | type | 비고 |
|:---:|:---:|:---:|
| mode | text | **정렬기준** <br> 0:날짜시간(최신순) <br> 1:좋아요 수 <br> 2: 댓글 없는 게시글 |

#### Request Sample
GET (서버 ip)/posts/0

#### Response
> Type: JSON <br>
> Seccess Status Code: 200

json 객체

#### Response Sample


--- 

### 2-2. 게시글 상세 조회 및 댓글 조회
게시글 **상세 내용**과 **게시글과 관련된 댓글** 반환
ex. 

#### Sub URI
/posts/:p_id

#### HTTP Method
GET 

#### Request Parameter
| name | type | 비고 |
|:---:|:---:|:---:|
| p_id | int  | 게시글 id |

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
/posts

#### HTTP Method
POST 

#### Request Sample

<pre>
<code>
POST (서버 ip)/posts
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
/posts/:p_id

#### HTTP Method
PUT

#### Request Parameter
| name | type | 비고 |
|:---:|:---:|:---:|
| id | int  | 수정할 posts 고유 id |

#### Request Sample
<pre>
<code>
PUT (서버 ip)/posts/5a54c286e8a71d136fb5378e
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
/posts/:p_id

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


### 4. 마이페이지 

| 기능 | HTTP 메소드 | HTTP URL | 
|:---:|:---:|:---:|
| 프로필 조회  | GET  | (서버ip)/my/:u_id{ ... } |
| 프로필 수정 | PUT | (서버ip)/my/:u_id { ... } |
| 작성글 조회 | GET  | (서버ip)/my/post/:u_id |
| 북마크 조회 | GET | (서버ip)/my/book/:u_id |
| 좋아요한 글 조회 | GET | (서버ip)/my/like/:u_id |


### 4-1. 프로필 조회
프로필 조회

#### Sub URI
/my

#### HTTP Method
GET 

#### Request Sample
DEELETE (서버 ip)/my
#### Response
> Type: JSON <br>
> Seccess Status Code: 200

#### Response Sample


