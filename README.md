# USD/KRW 환율 분석 (FRED DEXKOUS 자동 수집)

원/달러 일별 환율(FRED DEXKOUS)을 GitHub가 매일 받아 오고, 웹앱이 그 데이터로 월평균, 1년·3년 평균, 현재가와 3년 평균의 차이를 계산해 보여줍니다.

- 서버나 API 키가 필요 없습니다. 모두 GitHub 무료 기능(Actions, Pages)으로 동작합니다.
- 앱과 데이터가 같은 사이트에 있어서 브라우저 보안 정책(CORS) 문제가 생기지 않습니다.

## 파일 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 앱 화면과 계산 |
| `data/dexkous.csv` | FRED에서 받은 일별 환율 (Actions가 자동으로 만들고 갱신) |
| `data/meta.json` | 마지막 수집 시각 |
| `.github/workflows/update-fred.yml` | 매일 수집하고 배포하는 자동 작업 |
| `manifest.webmanifest`, `sw.js`, `icons/` | 휴대폰 홈 화면 설치(웹앱)와 오프라인 보기 |

## 처음 설정 (약 10분, 한 번만)

1. **저장소 만들기**
   GitHub에 로그인한 뒤 오른쪽 위 **+** → **New repository**를 누릅니다. 이름은 예를 들어 `usdkrw`로 하고 **Public**을 선택한 다음 **Create repository**를 누릅니다.
   (무료 요금제에서는 Public 저장소만 Pages를 쓸 수 있습니다. 공개되는 것은 앱 코드와 FRED 공개 데이터뿐입니다.)

2. **파일 올리기**
   새 저장소 화면의 **uploading an existing file** 링크를 누르고, 압축을 푼 폴더 안의 파일과 폴더를 모두 끌어다 놓은 뒤 **Commit changes**를 누릅니다.
   - Mac에서는 `.github` 폴더가 숨김 폴더라 끌어다 놓을 때 빠질 수 있습니다. 올린 뒤 저장소에 `.github` 폴더가 없으면 아래처럼 직접 만들어 주세요.
     **Add file** → **Create new file** → 파일 이름 칸에 `.github/workflows/update-fred.yml` 입력 → 같은 이름 파일의 내용을 붙여 넣기 → **Commit changes**

3. **Pages 켜기**
   저장소의 **Settings** → 왼쪽 **Pages** → **Build and deployment**의 Source를 **GitHub Actions**로 바꿉니다.

4. **처음 한 번 실행하기**
   **Actions** 탭으로 갑니다. 처음이면 "I understand my workflows…" 버튼을 눌러 켭니다. 그다음 왼쪽 **FRED 환율 수집·배포** → 오른쪽 **Run workflow** → **Run workflow**를 누릅니다.
   1~2분 뒤 초록색 체크가 뜨면 완료입니다.

5. **앱 열기**
   `https://<내 GitHub 아이디>.github.io/usdkrw/` 로 접속합니다. (Settings → Pages 화면에도 주소가 나옵니다.)
   - 휴대폰: Safari는 공유 → **홈 화면에 추가**, Chrome은 메뉴 → **앱 설치** 또는 **홈 화면에 추가**

이후로는 아무것도 하지 않아도 매일 오전 8시 17분(한국 시간)에 자동으로 갱신됩니다.

## 알아 두면 좋은 점

- **현재가 날짜:** FRED는 일별 값을 매주 월요일(미국 시간)에 한 주치씩 올립니다. 그래서 현재가는 보통 1~2주 전 날짜입니다.
- **예약 실행 지연:** GitHub의 예약 실행은 서버가 붐비면 몇십 분 늦어질 수 있습니다.
- **수동 갱신:** 바로 갱신하고 싶으면 Actions 탭에서 **Run workflow**를 누르면 됩니다.
- **실패 알림:** 수집이 실패하면(예: FRED 점검) GitHub가 이메일로 알려 줍니다. 앱은 마지막으로 성공한 데이터를 계속 보여줍니다.
- **장기간 방치:** 저장소에 오랫동안 아무 활동이 없으면 GitHub가 예약 실행을 멈출 수 있습니다. 이 작업은 데이터가 바뀔 때마다(보통 매주) 커밋하기 때문에 대개 문제가 없습니다. 혹시 멈추면 Actions 탭에서 다시 켜면 됩니다.

## 계산 기준

- **월평균:** 그달 거래일 값의 평균 (FRED가 발표하는 월별 시리즈 EXKOUS와 같은 값)
- **1년·3년 평균:** 다 끝난 최근 12·36개월 월평균의 평균
- **그래프의 3년 평균선:** 각 월 기준 직전 36개월(해당 월 포함)의 평균
- **진행 중인 달:** 아직 거래일이 다 채워지지 않은 마지막 달은 점선으로 표시하고 평균 계산에서 뺍니다.
- **현재가(맨 위 큰 숫자):** 한국은행 ECOS 원/달러 매매기준율의 가장 최근 영업일 값
- **그 밖의 모든 값:** FRED DEXKOUS 기준 (평균, 차이, 그래프, 월별 표)

## 데이터 출처

- Board of Governors of the Federal Reserve System (US), South Korean Won to U.S. Dollar Spot Exchange Rate [DEXKOUS], FRED, Federal Reserve Bank of St. Louis.
- 한국은행 경제통계시스템(ECOS), 원/미국달러 매매기준율.

`data/` 폴더의 환율 데이터는 위 기관의 자료이며, 아래 라이선스의 대상이 아닙니다. 각 기관의 이용 조건을 따릅니다.

## 라이선스

이 저장소의 코드(`index.html`, `sw.js`, `manifest.webmanifest`, `icons/`, `.github/` 등)는 [MIT 라이선스](LICENSE)로 공개합니다.
