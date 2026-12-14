# Postman API Test Portfolio

![Newman API Test](https://github.com/yoplekiller/PostmanPortfolio/actions/workflows/newman-test.yml/badge.svg)
[![View Test Report](https://img.shields.io/badge/Report-View%20Now-blue)](https://yoplekiller.github.io/PostmanPortfolio/report.html)

## 개요

Postman Collection을 작성하고 Newman CLI + GitHub Actions로 자동화한 API 테스트 포트폴리오입니다.
① TMDB(영화 데이터베이스) 실제 API 대상 테스트, ② 배달의민족 도메인 기반 유형 매트릭스를
Postman Mock Server로 시뮬레이션한 테스트, ③ OpenAPI 명세 → AI 테스트케이스 생성,
④ **직접 만든 커머스 주문 서비스(CommerceQAToolkit) API의 주문 → 배송 → 반품 흐름 + 인증 회귀 테스트**로 구성되어 있습니다.

## 1. TMDB API 테스트

## 테스트 구성

| Request | 설명 | 유형 |
|---------|------|------|
| Get Popular Movies | 인기 영화 목록 조회 | 정상 |
| Search Movie | 키워드 검색 결과 확인 | 정상 |
| Get Movie Detail | 특정 영화 상세 정보 조회 | 정상 |
| Invalid API Key | 잘못된 API 키로 401 응답 확인 | 비정상 |
| Not Found Movie | 존재하지 않는 ID로 404 응답 확인 | 비정상 |

## 검증 항목

- 상태 코드 검증 (200 / 401 / 404)
- 응답 필드 존재 여부 확인
- 응답 데이터 타입 검증
- 검색 결과 키워드 포함 여부 확인
- 비정상 케이스 에러 메시지 확인

## 기술 스택

- Postman
- Newman CLI
- newman-reporter-htmlextra
- GitHub Actions (매주 월요일 자동 실행)

## 실행 방법

```bash
npm install -g newman newman-reporter-htmlextra

newman run "MOVIE_API_TEST.postman_collection.json" \
  -e "TMDB ENV.postman_environment.json" \
  --env-var "api_key=YOUR_TMDB_API_KEY" \
  --env-var "movie_id=550" \
  -r htmlextra --reporter-htmlextra-export report.html
```

---

## 2. 배달방식 유형 매트릭스 Mock API 테스트

실무(배달의민족)에서 가게 오픈/마감 상태와 배달방식(가게배달/한집배달/알뜰배달/픽업/매장)별 on/off 값을
Postman으로 확인했던 경험을 기반으로, "이커머스는 유형별로 다르게 동작한다"는 설계 관점을 검증한
포트폴리오입니다. 실제 배민 API는 로그인/인증이 필요해 외부에서 직접 호출할 수 없기 때문에,
**Postman Mock Server로 유형별 응답을 시뮬레이션하고 Newman으로 검증**하는 방식을 택했습니다.
(TMDB 컬렉션이 실제 API를 호출하는 것과 달리, 이 컬렉션은 "유형 매트릭스를 설계하고 mock으로
재현·자동검증하는 능력"을 보여주는 것이 목적입니다.)

### 검증 케이스

| # | shop_status | 배달방식 조합 | 검증 포인트 |
|---|---|---|---|
| 1 | OPEN | store_delivery: true | 주문 가능, delivery_fee 필드 존재 |
| 2 | CLOSED | store_delivery: true | 배달방식 flag가 on이어도 가게 마감이면 주문 불가로 판정되어야 함 |
| 3 | OPEN | pickup만 true | 픽업만 가능한 응답 구조 확인, delivery_fee는 null |
| 4 | OPEN | 전체 false | 주문 가능한 방식이 하나도 없는 빈 상태 확인 |

각 요청의 Test Script는 응답 필드 존재 여부뿐 아니라, `shop_status`와 `delivery_types` 값으로
`isOrderable`(주문 가능 여부)을 실제 클라이언트처럼 파생시켜 검증합니다 — 단순 상태코드 체크를 넘어
비즈니스 로직 자체를 테스트로 표현한 부분이 이 컬렉션의 핵심입니다.

자세한 설계 배경은 [`docs/delivery_type_test_design.md`](./docs/delivery_type_test_design.md) 참고.

### 실행 방법

```bash
# Postman에서 DELIVERY_TYPE_MOCK_TEST.postman_collection.json을 Import 후
# 우클릭 "Mock collection"으로 생성한 Mock URL을 base_url로 사용
newman run "DELIVERY_TYPE_MOCK_TEST.postman_collection.json" \
  -e "DELIVERY_MOCK_ENV.postman_environment.json" \
  --env-var "base_url=YOUR_POSTMAN_MOCK_URL" \
  -r htmlextra --reporter-htmlextra-export delivery-report.html
```

CI에서는 GitHub secret `DELIVERY_MOCK_URL`이 설정된 경우에만 이 테스트가 자동 실행됩니다.

---

## 3. OpenAPI 명세 → AI 기반 Postman 테스트케이스 자동 생성

`generate_api_tests.py`에 OpenAPI 명세(YAML/JSON)를 넣으면, 엔드포인트마다 Groq(GPT-OSS 120B)가
정상/경계값/상태전이/예외처리 관점의 테스트케이스를 설계하고, Postman 컬렉션(+ mock 응답 + 설계 문서)을
자동 생성합니다.

**설계 포인트 — LLM 산출물을 그대로 실행하지 않음**: LLM은 "테스트 의도"(카테고리, 조건, 기대 응답)까지만
JSON으로 만들고, 실제로 실행되는 Postman test script(JS)는 파이썬 코드가 그 JSON을 결정적으로 컴파일해서
만듭니다. 또한 LLM이 같은 엔드포인트 안에서 서로 다른 케이스에 동일한 경로 파라미터(예: 같은 `userId`)를
중복으로 준 사례가 실제로 있었는데, Postman(및 Mock Server)은 method+path로 요청을 매칭하기 때문에
그대로 두면 여러 테스트케이스가 같은 URL에서 충돌합니다. 이 문제를 프롬프트로 매번 피해가길 기대하는 대신,
`dedupe_path_params()`가 충돌을 감지해 코드 레벨에서 값을 강제로 구분하도록 만들었습니다.

### 예시: Coupon API

샘플 명세 [`openapi/coupon_api_spec.yaml`](./openapi/coupon_api_spec.yaml)(쿠폰 발급/사용/조회, 상태전이+경계값이
있는 도메인)로 실행한 결과 [`COUPON_API_TEST.postman_collection.json`](./COUPON_API_TEST.postman_collection.json) —
3개 엔드포인트에서 17개 테스트케이스가 생성되었고, 로컬 mock 서버로 17 requests / 49 assertions 전부 통과를
확인했습니다. 설계 근거는 [`docs/coupon_api_spec_test_design.md`](./docs/coupon_api_spec_test_design.md) 참고.

### 실행 방법

```bash
pip install -r requirements.txt   # groq, pyyaml, python-dotenv
# .env에 GROQ_API_KEY 설정 (.env.example 참고)
python generate_api_tests.py openapi/coupon_api_spec.yaml

# Postman에서 생성된 컬렉션 Import → Mock Server 생성 → base_url로 사용
newman run "COUPON_API_TEST.postman_collection.json" \
  -e "COUPON_API_MOCK_ENV.postman_environment.json" \
  --env-var "base_url=YOUR_POSTMAN_MOCK_URL"
```

CI에서는 GitHub secret `COUPON_MOCK_URL`이 설정된 경우에만 이 테스트가 자동 실행됩니다.

---

## 4. 직접 만든 커머스 서비스 API — 주문 흐름 + 인증 회귀 (2026-12-14)

대상: [CommerceQAToolkit](https://github.com/yoplekiller/CommerceQAToolkit)(직접 만든 오픈마켓형 주문 서비스, FastAPI).
남의 API(TMDB)나 Mock이 아니라 **내가 설계한 상태 전이·금액 규칙을 Postman으로 끝까지 따라가며 검증**하는 컬렉션입니다.

**흐름** (요청 40개 · 검증 48개, 값은 collection 변수로 다음 요청에 넘김)

| 폴더 | 검증 |
|---|---|
| 1. 회원 | 매 실행 새 이메일로 가입 → 같은 이메일 재가입 409 → 로그인 · 미가입 404 |
| 2. 장바구니·결제 | 19,800원 무료배송 경계 안내 금액, 총액 = 상품 + 배송 − 할인, QA 도구로 쿠폰 발급 → 결제 → **재고 −2 · 장바구니 비움 · 쿠폰 사용 처리** |
| 3. 판매자·택배사 | 토큰 없음 / 틀린 토큰 / **QA 토큰을 판매자 자리에** → 전부 401, 한 단계 건너뛰기 409, 배송 시작 후 고객 취소 409, 택배사 이력 |
| 4. 반품 | 반품 승인 → **재고·쿠폰이 결제 전으로 한 번만 복구**(재승인 409), 이력 6단계 순서 |
| 5. 주문 예외 | 품절 409, 수량 0·100 → 400, 1회 구매 제한 400, 취소 주문 구매확정 409 |
| 6. 어드민 보안(S2 회귀) | 인증 없이 `PATCH /admin/products/1 {"price": 1}` → **401 + 가격 그대로** |

**컬렉션이 실제로 잡는지 확인**: 같은 컬렉션을 인증 수정 **전** 커밋의 서버에 돌리면 48개 중 **8개 실패** —
무인증 1원 가격 변경이 성공해 "가격 변화 없음"이 깨지고, 무인증 상태 변경이 주문을 이미 움직여서 다음 단계까지 실패합니다.
수정 후 서버(로컬·CI)와 공개 데모에서는 48/48 통과.

**CI**: 공개 데모를 건드리지 않도록, 워크플로가 CommerceQAToolkit 레포를 체크아웃해 **CI 안에서 서버를 띄운 뒤** Newman을 실행합니다(별도 job, 리포트는 artifact `commerce-toolkit-report`).

### 실행 방법

```bash
# 로컬: CommerceQAToolkit 서버를 띄운 뒤 (uvicorn app.main:create_app --factory)
newman run "COMMERCE_TOOLKIT_API_TEST.postman_collection.json" \
  -e "COMMERCE_TOOLKIT_LOCAL_ENV.postman_environment.json"

# 공개 데모: 토큰을 비워 두면 데모 서버 /config 에서 받아 옴 (첫 접속 30초 정도)
newman run "COMMERCE_TOOLKIT_API_TEST.postman_collection.json" \
  --env-var "base_url=https://commerce-qa-toolkit.onrender.com"
```

## 최근 정리 (2026-12-09)

- 4월에 만든 테스트 결과 파일(`report.html`)이 저장소에 그대로 올라가 있어서 지웠습니다. 최신 결과는 매일 자동으로 새로 만들어져 위의 **View Test Report** 링크에 올라갑니다.
