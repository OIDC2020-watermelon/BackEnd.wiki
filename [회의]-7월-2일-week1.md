### 개요
- 일시 및 장소: 2020. 7. 2. 목요일 오후 3:00 / 행아웃으로 진행
- 참석자: 화목, 창권, 용민, 혜형, 진리 (총 5인)

### 공지사항
- 회의 일시: 매주 월요일 저녁 9시

### 논의 내용
- DB 설계 툴: ERD Cloud 
- **핵심 기능 도출**
> 1. 기본 기능 (회원 관리/공연 관리/예매 관리) 완성 후 
> 1. 핵심 기능인 모니터링 시스템 구현
- 이슈 & PR template, 커밋 메시지 룰 정하기
- milestones 작성: 회원 서비스, 공연 서비스, 예매 서비스
- **역할 분담**
> - Back end: 회원 by 화목, 공연 by 창권, 예매 by 용민
> - Front end: 메인 페이지/로그인 페이지 by 진리, 공연 페이지 by 혜형

### 추후 논의
- CI/CD 적용 일시

### BackEnd
- 개발 툴: intelliJ
- 빌드 도구: gradle
- 클래스 및 메서드 네이밍 룰 (슬랙 backend 채널 참고)
- 프로젝트 명, 서비스 명, 패키지 명 및 패키지 구조 통일
- DB 네이밍 통일 

### FrontEnd
- 개발 툴 : vsCode
- 커밋 컨벤션, 기술 스택 (FrontEnd READ.ME 참고)
- src 폴더 구조
### 
    .
    src                     # Source files
    ├── components                    # 화면만을 담당하는 컨포넌트들
    ├── containers                    # State를 담당하는 컴포넌트들 
    ├── lib                           # 각종 유틸 파일들
    ├── pages                         # react-router-dom 따라 보여주는 페이지 컴포넌트들
    ├── types                         # 각종 타입과 인터페이스
    └── models                        # redux saga 혹은 useReducer + useContext에 대한 파일들

### To do (7/11 회의 전까지)
- 마일스톤 완료
- auto/scheduled 스케일링에 적합한 클라우드 기술 조사