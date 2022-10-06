ComgongBOT Ver1.0
===
성결대학교 컴퓨터공학과 팀 HELPER의 졸업작품 ComgongBOT 개발일지를 작성한다.

작성에는 내가 담당했던 파트와 핵심 로직부분을 작성한다.

- - -
프로젝트 구조
===
![컴공봇 아키텍쳐-컴공봇 userflow drawio](https://user-images.githubusercontent.com/33346331/193718858-56ac8fbe-4b3a-485b-bdc5-c937c5b32bd3.png)
* 모든 서비스는 사용자의 채널 추가와 이메일 인증 검증 작업을 통해 진행될 수 있게 끔 제한성을 설계
* 학과 전용 서비스 데이터는 크롤링과 스케줄링 등의 자동화 작업으로 매번 갱신&가공
* 학과 개인 서비스 데이터는 사용자의 입력 값과 학번별 졸업 조건 내용으로 갱신&가공
* 또한, 학과 개인 서비스의 학번별 졸업 조건 데이터는 어드민 웹 페이지를 제작해 비개발자인 학과 관계자가 어드민 단위가 되어 해당 데이터를 제어할수 있게 끔 연동
- - -
개발 내용
===
## 인프라 구축
### 카카오 챗봇 생성
* 카카오 오픈 빌더 챗봇 프로젝트 생성 -> 제네릭 메뉴 설정 -> 웰컴,폴백,탈출 블록을 작성
### Firebase 프로젝트 생성
* Firebase 프로젝트 생성 -> 요금을 `Blaze`로 설정 -> NodeJS 프로젝트에 연동
### CI/CD 생성
* [Main branch의 commit 단위로만 연동한 Firebase에 자동 배포되게 끔 작성](https://github.com/Team-Helper/ComgongBOT/blob/main/.github/workflows/main.yml) 또한, 해당 workflow 수행에는 저장소 설정에 `FIREBASE_TOKEN` 값 명시가 필요
### 테스트 프레임워크 생성
* > npm install mocha chai supertest --save-dev

* BDD 스타일의 API 테스트 환경을 주도하고자 `chai`와 `supertest`를 사용

## 라우팅 처리
### 미들웨어/컨트롤러 구분
```
app.use('/public', publicHub);
app.use('/public/service', publicService);
```
제네릭 메뉴로 등록된 서비스를 통해 해당 서비스 지원목록 중 하나를 선택하여 해당 내용을 상세하게 볼 수 있게 끔 모듈을 구분해서 작성

## 학과 공용 서비스
### 크롤링 인증 key 값 검증
        if (req.body.admin === functions.config().service_key.admin) {
            . . .
        } else {
            console.error('No have key');
            res.sendStatus(400);
        }
모든 크롤링은 요청자로부터 `어드민 key 값`을 body에 포함해 요청되었는지를 확인 후 수행
### 1. 게시판 형태 크롤링 및 DB 처리
            axios
                .get('https://www.sungkyul.ac.kr/computer/4101/subview.do') // 공지사항 페이지 주소
                .then(async (html) => {
                    const tableCrawling = new Object();
                    // eslint-disable-next-line id-length
                    const $ = cheerio.load(html.data);
                    for (let index = 1; index <= 5; index++) {
                        tableCrawling[index] = {
                            'title': $(
                                '#menu4101_obj256 > div._fnctWrap > form:nth-child(2) > div > table > tbody > t' +
                                'r:nth-child(' + index + ') > td.td-subject > a > strong'
                            )
                                .text()
                                .trim(),
                            'date': $(
                                '#menu4101_obj256 > div._fnctWrap > form:nth-child(2) > div > table > tbody > t' +
                                'r:nth-child(' + index + ') > td.td-date'
                            )
                                .text()
                                .trim(),
                            'url': $(
                                '#menu4101_obj256 > div._fnctWrap > form:nth-child(2) > div > table > tbody > t' +
                                'r:nth-child(' + index + ') > td.td-subject > a'
                            )
                                .attr('href')
                                .replace(/^/, 'https://www.sungkyul.ac.kr')
                        };
                    }
원본이 게시판 형태인 페이지를 크롤링 시도

카카오 챗봇 플랫폼이 제공하는 리스트 뷰 형태의 응답 블록 아이템 등록 개수가 최대5개인만큼

최상단 5개의 게시물 이름, 업로드날짜, 페이지 주소를 각각 추출

                    await admin
                        .database()
                        .ref('notice/')
                        .set(tableCrawling);
                    console.log('notice DB input Success');
추출 값을 해당 DB에 저장
### 2. 이미지 형태 크롤링 및 DB 처리
### 3. 교수진소개 크롤링 및 DB 처리
### 4. 바로가기 작성
### 5. 상세 내용 작성

## 학과 개인 서비스
## 설정
## 사용자 이메일 인증
## 입력 값 검증 API
## 테스트 코드
- - -
TMI
===
## Cold Start 이슈
## 결제 요금 최적화 이슈