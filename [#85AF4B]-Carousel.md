# Project 요구사항

### 슬라이드
    - 슬라이드에 이미지 1개씩 표현
    - 슬라이드 width, height 설정

### 이미지
    - 이미지는 1~10개 표시 가능
    - 이미지는 추가, 삭제가 가능

### 버튼
    - 슬라이드 안쪽 버튼 생성(left, right, default)
    - left, right, 둘다 표시 가능
    - opacity, position 값으로 버튼 위치 및 보이기, 숨기기 설정 
    - 각 화살표 클릭 시, 이전/이후 슬라이드로 이동

### 인디케이터
    - 해당 인디케이터를 클릭하면 이미지 슬라이드 이동
    - 현 이미지에 index에 맞게 active 효과
    - 버튼 클릭시 인디케이터 active 수정

### 실행
    - auto play 설정(자동으로 실행, ms로 시간 설정)
    - obj를 인자로 넘겨서 new Slide(obj); 로 실행
    - obj에 모든 값을 넣고 obj를 인자값으로 전달
    - 값을 넣지 않을 경우 default값으로 생성
