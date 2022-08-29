

METHOD | URL | Description | Request | Response1 | Response2
-- | -- | -- | -- | -- | --
GET | / | 사이트 접속 |   | 200 |  
{ |   |   |   |   |  
”message” : 전체 게시글 목록, |   |   |   |   |  
”data” : { |   |   |   |   |  
”postInfo” : , |   |   |   |   |  
”nftInfo” : |   |   |   |   |  
} |   |   |   |   |  
} |   |   |   |   |  
POST | /user/join | 회원가입 | { |   |  
”user_id” : string |   |   |   |   |  
”nickname” : string |   |   |   |   |  
”password” : string |   |   |   |   |  
} | 200 |   |   |   |  
{ |   |   |   |   |  
”message” : “New User account created”, |   |   |   |   |  
”data” : { |   |   |   |   |  
”user_id” : string, |   |   |   |   |  
”nickname” : string, |   |   |   |   |  
”address” : string, |   |   |   |   |  
”token_amount” : int, |   |   |   |   |  
”eth_amount” : int, |   |   |   |   |  
”waiting_time : string, |   |   |   |   |  
”created_at : string |   |   |   |   |  
}, |   |   |   |   |  
”user_nftInfo_notsell” : { |   |   |   |   |  
”content_id”: number, |   |   |   |   |  
”link”:string |   |   |   |   |  
}, |   |   |   |   |  
”user_nftInfo_sell” : { |   |   |   |   |  
”content_id” : number, |   |   |   |   |  
”link” : string |   |   |   |   |  
}, |   |   |   |   |  
} | 400 |   |   |   |  
{ |   |   |   |   |  
”message1” : userId already exists |   |   |   |   |  
} |   |   |   |   |  
{ |   |   |   |   |  
”message2” : nickname already exists |   |   |   |   |  
} |   |   |   |   |  
POST | /user/login | 로그인 | { |   |  
”user_id” : string, |   |   |   |   |  
”password” : string |   |   |   |   |  
} | 200 |   |   |   |  
{ |   |   |   |   |  
”access_token”: “Token”(string) |   |   |   |   |  
} | 400 |   |   |   |  
{ |   |   |   |   |  
”message” : “Unauthrized” |   |   |   |   |  
} |   |   |   |   |  
GET | /user/info | 사용자 정보 조회 | “headers” : |   |  
{ |   |   |   |   |  
authorization : Token |   |   |   |   |  
} |   |   |   |   |  
200 |   |   |   |   |  
{ |   |   |   |   |  
”message” : Completed search, |   |   |   |   |  
”data” : { |   |   |   |   |  
”user_id” : string, |   |   |   |   |  
”nickname” : string, |   |   |   |   |  
”address” : string, |   |   |   |   |  
”token_amount” : int, |   |   |   |   |  
”eth_amount” : int, |   |   |   |   |  
”waiting_time : string, |   |   |   |   |  
”created_at : string |   |   |   |   |  
}} |   |   |   |   |  
GET | /board/posts | 게시물 조회 |   | 200 |  
{ |   |   |   |   |  
”message” : Completed search, |   |   |   |   |  
”data” : { |   |   |   |   |  
”post_id” : Number, |   |   |   |   |  
”user_id” : String, |   |   |   |   |  
”title” : String, |   |   |   |   |  
”content” : String, |   |   |   |   |  
”image” : Buffer, |   |   |   |   |  
”place_name” : String, |   |   |   |   |  
”place_address” : String, |   |   |   |   |  
”reward” : Number, |   |   |   |   |  
”created_at” : Date |   |   |   |   |  
} |   |   |   |   |  
} | 404 |   |   |   |  
{ |   |   |   |   |  
”data” : null |   |   |   |   |  
} |   |   |   |   |  
POST | /board/newpost | 글쓰기 | { |   |  
”title” : string, |   |   |   |   |  
”content” : string, |   |   |   |   |  
”image” : Buffer, |   |   |   |   |  
”place_name” : string, |   |   |   |   |  
”place_address” : string |   |   |   |   |  
} | 200 |   |   |   |  
{ |   |   |   |   |  
”message” : Transaction success |   |   |   |   |  
”data” : { |   |   |   |   |  
”post_id” : Number, |   |   |   |   |  
”user_id” : String, |   |   |   |   |  
”title” : String, |   |   |   |   |  
”content” : String, |   |   |   |   |  
”image” : Buffer, |   |   |   |   |  
”place_name” : String, |   |   |   |   |  
”place_address” : String, |   |   |   |   |  
”reward” : Number, |   |   |   |   |  
”created_at” : Date |   |   |   |   |  
} |   |   |   |   |  
} | 404 |   |   |   |  
{ |   |   |   |   |  
”message” : Invalid access token |   |   |   |   |  
} |   |   |   |   |  
POST | /board/post_update | 사용자 게시글 수정 | { |   |  
”post_id” : Number, |   |   |   |   |  
”user_id” : string, |   |   |   |   |  
”title” : string, |   |   |   |   |  
”content” : string, |   |   |   |   |  
”image” : Buffer, |   |   |   |   |  
”place_name” : string, |   |   |   |   |  
”place_address” : string |   |   |   |   |  
} | 200 |   |   |   |  
{ |   |   |   |   |  
”message” : Post updated |   |   |   |   |  
”data” : { |   |   |   |   |  
”post_id” : number |   |   |   |   |  
} |   |   |   |   |  
} | 404 |   |   |   |  
{ |   |   |   |   |  
”data” : null |   |   |   |   |  
} |   |   |   |   |  
POST | /board/post_delete | 사용자 게시글 삭제 | { |   |  
”header” : Token |   |   |   |   |  
} |   |   |   |   |  
{ |   |   |   |   |  
”post_id” : Number |   |   |   |   |  
} | 200 |   |   |   |  
{ |   |   |   |   |  
”message” : Post removed |   |   |   |   |  
”data” : { |   |   |   |   |  
”post_num” : number, |   |   |   |   |  
} | 404 |   |   |   |  
{ |   |   |   |   |  
”message” : Invalid access token |   |   |   |   |  
} |   |   |   |   |  
GET | /board/postbyid | 특정 Id의 게시물 검색 | { |   |  
”header” : Token |   |   |   |   |  
} | 200 |   |   |   |  
{ |   |   |   |   |  
”message” : “complete search”, |   |   |   |   |  
”data” : { |   |   |   |   |  
”user_id” : string, |   |   |   |   |  
”post_id” : Number, |   |   |   |   |  
”title” : string, |   |   |   |   |  
”content” : string, |   |   |   |   |  
”image” : object, |   |   |   |   |  
”place_name” : string, |   |   |   |   |  
”place_address” : string |   |   |   |   |  
} |   |   |   |   |  
} | 404 |   |   |   |  
{ |   |   |   |   |  
”message” : Invalid access token |   |   |   |   |  
} |   |   |   |   |  
GET | /board/post/:post_id | post_id로 특정 게시물 검색 |   | 200 |  
{ |   |   |   |   |  
”message” : “complete search”, |   |   |   |   |  
”data” : { |   |   |   |   |  
”user_id” : string, |   |   |   |   |  
”post_id” : Number, |   |   |   |   |  
”title” : string, |   |   |   |   |  
”content” : string, |   |   |   |   |  
”image” : object, |   |   |   |   |  
”place_name” : string, |   |   |   |   |  
”place_address” : string |   |   |   |   |  
} |   |   |   |   |  
} | 404 |   |   |   |  
{ |   |   |   |   |  
”data” : null |   |   |   |   |  
} |   |   |   |   |  
POST | /token/transfer_20 | 사용자 erc20 토큰 전송 | { |   |  
”header” : Token |   |   |   |   |  
} |   |   |   |   |  
{ |   |   |   |   |  
”user_id” : string, |   |   |   |   |  
”password” : string, |   |   |   |   |  
”recipient” : “user2_id”, |   |   |   |   |  
”transfer_amount” : number |   |   |   |   |  
} | 200 |   |   |   |  
{ |   |   |   |   |  
”message” : Transfer success |   |   |   |   |  
”data” : { |   |   |   |   |  
”tx” : string |   |   |   |   |  
} |   |   |   |   |  
} | 404 |   |   |   |  
{ |   |   |   |   |  
”message1” : Invalid access token |   |   |   |   |  
} |   |   |   |   |  
{ |   |   |   |   |  
”message2” : Can’t execute request |   |   |   |   |  
} |   |   |   |   |  
POST | /token/transfer_721 | Erc721 전송 | { |   |  
”header” : Token |   |   |   |   |  
} |   |   |   |   |  
{ |   |   |   |   |  
”user_id” : string, |   |   |   |   |  
”password” : string, |   |   |   |   |  
”recipient” : string, |   |   |   |   |  
”token_id” :string |   |   |   |   |  
} | 200 |   |   |   |  
{ |   |   |   |   |  
”message” : Transfer success, |   |   |   |   |  
”sender” : string, |   |   |   |   |  
”recipient” : string, |   |   |   |   |  
”token_id” : string, |   |   |   |   |  
} | 404 |   |   |   |  
{ |   |   |   |   |  
”message1” : Invalid access token |   |   |   |   |  
} |   |   |   |   |  
{ |   |   |   |   |  
”message2” : Not owner of NFT |   |   |   |   |  
} |   |   |   |   |  
POST | /token/mint | NFT 발행 | { |   |  
”header” : Token |   |   |   |   |  
} |   |   |   |   |  
{ |   |   |   |   |  
”formData” : string |   |   |   |   |  
} | 200 |   |   |   |  
{ |   |   |   |   |  
"message": Your NFT is created, |   |   |   |   |  
"data": { |   |   |   |   |  
"token_id": string, |   |   |   |   |  
”token_amount” : Number |   |   |   |   |  
} |   |   |   |   |  
} | 400 |   |   |   |  
{ |   |   |   |   |  
"message” : Can’t execute request |   |   |   |   |  
} |   |   |   |   |  
POST | /token/buynft | 사용자 nft 구매 | { |   |  
”header” : Token |   |   |   |   |  
} |   |   |   |   |  
{ |   |   |   |   |  
"user_id": "김블록", |   |   |   |   |  
"password": "비밀번호", |   |   |   |   |  
"token_id": (구매할 NFT), |   |   |   |   |  
} | 200 |   |   |   |  
{ |   |   |   |   |  
"message": Transaction success, |   |   |   |   |  
"data": { |   |   |   |   |  
”TX” : string |   |   |   |   |  
} |   |   |   |   |  
} | 404 |   |   |   |  
{ |   |   |   |   |  
”message1” : Invalid access token |   |   |   |   |  
} |   |   |   |   |  
{ |   |   |   |   |  
”message2” : Seller isn’t owner |   |   |   |   |  
} |   |   |   |   |  
POST | /token/sellnft | 사용자 nft 판매 등록 | { |   |  
”header” : Token |   |   |   |   |  
} |   |   |   |   |  
{ |   |   |   |   |  
"token_id": string, |   |   |   |   |  
"price": Number |   |   |   |   |  
} | 200 |   |   |   |  
{ |   |   |   |   |  
"message": Sales-Registration completed, |   |   |   |   |  
"data": { |   |   |   |   |  
"token_Id": string, |   |   |   |   |  
”nftPrice” : number, |   |   |   |   |  
”isselling” : boolean |   |   |   |   |  
} |   |   |   |   |  
} | 404 |   |   |   |  
{ |   |   |   |   |  
”message1” : Not owner of NFT |   |   |   |   |  
} |   |   |   |   |  
400 |   |   |   |   |  
{ |   |   |   |   |  
”message” : Can’t execute request |   |   |   |   |  
} |   |   |   |   |  
POST | /token/cancelsale | NFT 판매 등록 취소 | { |   |  
”header” : Token |   |   |   |   |  
} |   |   |   |   |  
{ |   |   |   |   |  
”token_id” : string |   |   |   |   |  
} | 200 |   |   |   |  
{ |   |   |   |   |  
”message” : Sales-Registration canceled |   |   |   |   |  
”data” : { |   |   |   |   |  
”token_id” : string, |   |   |   |   |  
”isselling” : boolean |   |   |   |   |  
} |   |   |   |   |  
} | 404 |   |   |   |  
{ |   |   |   |   |  
”message1” : Not owner of NFT |   |   |   |   |  
} |   |   |   |   |  
400 |   |   |   |   |  
{ |   |   |   |   |  
”message” : Can’t execute request |   |   |   |   |  
} |   |   |   |   |  
GET | /token/findallnft | 모든 nft 조회 |   | 200 |  
{ |   |   |   |   |  
”message” : 모든 nft 정보를 불러옵니다. |   |   |   |   |  
{”data” : |   |   |   |   |  
”token_uri” : string, |   |   |   |   |  
”token_id” : string |   |   |   |   |  
} |   |   |   |   |  
} | 400 |   |   |   |  
{ |   |   |   |   |  
”message” : Can’t execute request |   |   |   |   |  
} |   |   |   |   |  
GET | /token/market | 마켓에 등록된 nft 조회 |   | 200 |  
{ |   |   |   |   |  
”content_id” : number, |   |   |   |   |  
”link” : string |   |   |   |   |  
}, | 400 |   |   |   |  
{ |   |   |   |   |  
”message” : Can’t execute request |   |   |   |   |  
} |   |   |   |   |  


