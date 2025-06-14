# 시각 장애인을 위한 실시간 식품 정보 제공 시스템

## 1. 프로젝트 개요

### 1.1 프로젝트 배경 및 필요성

시각장애인은 식품 구매 시 포장지에 기재된 영양 정보, 성분, 유통기한 등의 중요한 정보를 확인하기 어렵습니다. 점자 표기조차 없는 제품도 많고, 고령자나 저시력자에게도 접근성이 낮은 상황입니다.

따라서 본 프로젝트는 바코드 및 성분표 인식을 통해 정보를 추출하고, 이를 점자, 음성, 시각적으로 출력하는 시스템을 구현하여 정보 격차를 해소하고자 합니다.

### 1.2 프로젝트 목표

- 시각장애인, 고령자 등을 위한 식품 정보 접근성 향상
- 바코드 및 성분표 인식 기술을 활용한 정보 추출
- 점자/음성/시각 출력 방식 중 사용자가 선택 가능
- 알레르기 성분 등 개인화된 정보 강조 제공

---

## 2. 프로젝트 요약

이 시스템은 사용자가 촬영한 식품의 바코드와 성분표를 인식하고, 이를 실시간으로 점자, 음성, 시각적 정보로 출력하는 **스마트 정보 제공 서비스**입니다.

### 주요 기능

- **바코드 인식**: 제품명 및 식품 정보 조회
- **성분표 OCR**: 성분/영양소/알레르기 정보 추출
- **다양한 출력**: 점자 / 음성 / 시각적 출력 방식 지원
- **사용자 맞춤 필터링**: 알레르기 유발 성분 강조 표시

---

## 3. 시스템 구조

+ 시스템 흐름도

1. 사용자가 스마트폰으로 식품의 바코드 스캔
2. 바코드가 서버로 전송됨
3. 서버에서 바코드 인식 및 OCR 처리
4. 사용자 선택에 따라 결과가 점자, 음성, 시각적으로 출력됨

---

## 4. 설치 및 개발 환경

### 4.1 개발 환경

+ 모바일 앱 : Android Studio(JAVA)
+ 하드웨어 : Arduino Uno, 실시간 점자모듈
+ 운영체제 : Android 10+

### 4.2 설치 방법

```bash
# 저장소 클론
git clone https://github.com/Capstone-Team5/nutritutionApp.git
```

+ ocr.json :
앱 실행 시 바코드 스캔 작동을 위해 "../res/raw/"  디렉토리에 ocr.json 파일 삽입
---

## 5. 사용 라이브러리 및 API

+ Google ML Kit -Barcode Scanning API : 바코드 인식
+ Google Cloud Vision API : 이미지 내 텍스트(OCR) 추출
+ Google Text-to-Speech(TTS) : 음성 안내
+ 식품의약품안전처 공공데이터 Open API :
++ 식품 영양 정보 API
++ 바코드 제품명 API

---

## 6. API 상세 설명

### [6.1 식품 영양 정보 조회 API](https://www.data.go.kr/data/15127578/openapi.do#/API%20%EB%AA%A9%EB%A1%9D/getFoodNtrCpntDbInq01)
+  설명:
이 API는 식품명 또는 바코드를 입력받아 해당 식품의 영양성분(칼로리, 단백질, 지방, 탄수화물 등)을 조회할 수 있습니다.
식품의약품안전처에서 제공하는 공식 REST API로, JSON과 XML 포맷을 모두 지원합니다.
사용자는 원하는 영양성분을 선택하여 맞춤형 정보를 받을 수 있습니다.

+ 주요 특징:
무료로 제공되며, 개발계정 기준 일 10,000회 트래픽이 허용됩니다.

+ 예시 요청:
``` text
GET /openapi.do?serviceKey={API_KEY}&desc_kor=우유
```

+ 예시 응답:
``` json
{
  "desc_kor": "우유",
  "NUTR_CONT1": "66",   // 칼로리(kcal)
  "NUTR_CONT2": "3.3",  // 탄수화물(g)
  "NUTR_CONT3": "3.7",  // 단백질(g)
  "NUTR_CONT4": "3.6",  // 지방(g)
  ...
}
```

+ 영양정보 파싱 예시 코드 (Android Java):
```
// XML 응답에서 영양성분 추출 (일부)
if ("AMT_NUM1".equals(tagName) && selectedNutritionInfo.contains("칼로리")) {
    calories = parseToIntString(text) + " kcal";
}
if ("AMT_NUM2".equals(tagName) && selectedNutritionInfo.contains("탄수화물")) {
    carbohydrates = parseToIntString(text) + " g";
}
// ... 이하 생략
```

### [6.2 바코드 제품명 조회 API](https://www.foodsafetykorea.go.kr/api/openApiInfo.do?menu_grp=MENU_GRP31&menu_no=661&show_cnt=10&start_idx=1&svc_no=C005)
+ 설명:
이 API는 바코드 번호를 입력받아 해당 제품의 제품명, 제조사, 바코드번호 등 주요 정보를 조회합니다. 해당 프로젝트에서는 바코드 스캔 기능(ML Kit 등 활용)을 통해 바코드 값을 읽어오고, 이를 API에 전달하여 제품명을 추출합니다.

+ 예시 요청:
``` text
GET /api/product?barcode=8801115111111
```
+ 예시 응답:
``` json
{
  "product_name": "서울우유",
  "manufacturer": "서울우유협동조합",
  "barcode": "8801115111111"
}
```

+ 바코드 스캔 및 제품명 추출 예시 코드(Android Java):
``` java
scanner.startScan()
.addOnSuccessListener(barcode -> {
    String rawValue = barcode.getRawValue();
    if (rawValue != null) {
        // 바코드 값으로 제품명 조회
        executorService.execute(new FetchFoodRunnable(rawValue));
    }
});
```

---

## 7. 결과물

**예시 화면** (추후 추가):

| 바코드 스캔 화면 | 성분표 인식 결과 화면 |  
|------------------|------------------------|  
| <img src="https://github.com/user-attachments/assets/ff33cb47-da0a-4353-9e32-4eeed02ace31" width="300"/> | <img src="https://github.com/user-attachments/assets/711714ba-58ea-4312-b206-9601d9020bff" width="300"/> |  

| 알레르기 유발 성분 강조 표시 | 점자 출력 |
|------------------------------|-----------|
| <img src="https://github.com/user-attachments/assets/7f5776b0-1f37-4f78-a4b4-40b9290d95a7" width="300"/> | <img src="https://github.com/user-attachments/assets/704c38e5-9e4d-467b-bf6c-03be17d5dc6d" width="300"/> |




---

## 8. 유즈케이스 다이어그램

이미지 추가

---

## 9. 향후 발전 방향

- 실사용 점자향상모듈 연동 
- QR코드 기반 제품도 추가
- 다국어 OCR 지원 (수입 제품 대응)
- AI 기반 식품 이미지 분류 기능 확장
