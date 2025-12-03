<h1 align="center" style="
    font-size: 46px;
    font-weight: 700;
    color:#3399cc;
    border-bottom: 3px solid #3399cc;
    display: inline-block;
    padding-bottom: 6px;
">
   맛집기행
</h1>
<p align="center" style="font-size:15px; color:#888;">보금이의 맛집기행</p>


---

###  프로젝트 구조 (Project Structure)

```bash
Gourmet-Note-App/
├── Gourmet-Note-App/
│   ├── ContentView.swift             # 앱의 최상위 진입점 (RootView 호스팅)
│   ├── Ⅰ. Core/
│   │   ├── Model/
│   │   │   ├── Restaurant.swift      # 핵심 데이터 모델 (Restaurant 구조체, PriceLevel 열거형)
│   │   │
│   │   ├── Store/
│   │   │   ├── RestaurantStore.swift # 데이터 저장, 로드, 필터링, 정렬 로직, SampleData 포함 (@ObservableObject)
│   │   │
│   ├── Ⅱ. Views/
│   │   ├── Root/
│   │   │   ├── RootView.swift        # 메인 뷰: 지도/목록 전환, 검색, 툴바 관리
│   │   │
│   │   ├── List/
│   │   │   ├── RestaurantListView.swift  #  목록 표시 및 네비게이션 관리
│   │   │   ├── RestaurantRow.swift       #  목록의 개별 행 디자인
│   │   │
│   │   ├── Detail/
│   │   │   ├── RestaurantDetailView.swift  # 상세 정보 표시 및 지도 임베딩
│   │   │
│   │   ├── Form/
│   │   │   ├── AddOrEditView.swift     #  맛집 추가 및 수정 폼 로직
│   │   │
│   │   ├── Map/
│   │   │   ├── RestaurantMapView.swift   #  전체 맛집 지도 표시
│   │   │
│   ├── Ⅲ. Helpers/
│   │   ├── Theme/
│   │   │   ├── AppTheme.swift          # 플랫폼별 색상, CardStyle 등 UI 테마 정의
│   │   │
│   │   ├── UI/
│   │   │   ├── RatingStars.swift       #  재사용 가능한 별점 시각화 컴포넌트
│   │
└── ... (Assets 및 기타 파일)
