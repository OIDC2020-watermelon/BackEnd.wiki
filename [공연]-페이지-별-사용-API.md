
product가 하나하나의 큰 공연 상품입니다. 큰 공연 상품 안에 1회차, 2회차...의 show가 있는 구조입니다.    


## PPT자료 페이지 기준입니다.
### p21
- `/products/themes/HOT_ISSUE?pageSize=5`
- `/products/themes/NEW?pageSize=5`
- `/products/themes/COMMING_SOON?pageSize=5`
- `/promotions/`

> swagger상에 여러가지 페이지네이션 parameter들이 있는데 이 중 pageSize와 pageNumber만 쓰면 됩니다.(~패키지를 가져다쓰다보니...~)     
themeType(테마종류) : HOT_ISSUE, NEW, COMMING_SOON  
rRated(영화관람등급): INFANT(6),CHILD(12),TEEN(15),ADULT(19)  

### p22
- `/products/search?category=CONCERT&keyword=a&pageSize=10&pageNumber=0`
> category: CONCERT, PLAY, CLASSIC_DANCE, EXHIBITION_EVENT

### p25
- `/artists/search?keyword=a&pageSize=5&pageNumber=0`

### p26
- `/places/search?keyword=a&pageSize=5&pageNumber=0`

### p27
- `/products/`
> 전체 상품 다 가져옴

### p28~p31
- `/products/1`
> 댓글과 공연장 정보 등을 한번에 다 가져옵니다.


### p33
- `/artists/1`

### p34
- `/places/1`
