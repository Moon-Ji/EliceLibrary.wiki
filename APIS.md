|Page|URL|method|
|:--:|:--:|:--:|
|메인 페이지|`/`|GET|
|회원가입|`/signup`|POST|
|회원가입 페이지|`/signup`|GET|
|로그인|`/login`|POST|
|로그인 페이지|`/login`|GET|
|로그아웃|`/logout`|GET|
|책 상세 페이지|`/book_info/<int:book_id>`|GET|
|리뷰 작성|`/book_info/<int:book_id>`|POST|
|대여 기록|`/rent_log`|GET|
|책 대여|`/rent_book/<int:book_id>`|GET|
|책 반납 페이지|`/rent_book_list`|GET|
|책 반납하기|`/return_book/<int:info_id>`|GET|