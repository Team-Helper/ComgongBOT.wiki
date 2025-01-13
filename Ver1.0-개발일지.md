ComgongBOT Ver1.0
===
성결대학교 컴퓨터공학과 팀 HELPER의 졸업작품 ComgongBOT 개발일지를 작성한다.

작성에는 내가 담당했던 파트와 핵심 로직부분을 작성한다.

또한, 중복된 내용은 한번만 기재하고 추가적인 부분만 작성한다.

- - -
프로젝트 구조
===
![컴공봇 아키텍쳐-컴공봇 userflow drawio](https://user-images.githubusercontent.com/33346331/193718858-56ac8fbe-4b3a-485b-bdc5-c937c5b32bd3.png)
* 모든 서비스는 사용자의 채널 추가와 이메일 인증 검증 작업을 통해 진행될 수 있게 끔 특수성을 설계
* 학과 공용 서비스 데이터는 크롤링과 스케줄링 등의 자동화 작업으로 매번 갱신&가공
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
* [Main branch의 commit 단위로만 연동한 Firebase에 자동 배포되게 끔 작성](https://github.com/Team-Helper/ComgongBOT/blob/main/.github/workflows/main.yml) 
* 또한, 해당 workflow 수행에는 저장소 설정에 `FIREBASE_TOKEN` 값 명시가 필요
### 테스트 프레임워크 생성
> npm install mocha chai supertest --save-dev

* BDD 스타일의 API 테스트 환경을 주도하고자 `chai`와 `supertest`를 사용

## 라우팅 처리
### 미들웨어/컨트롤러 구분
```
app.use('/public', publicHub);
app.use('/public/service', publicService);
```
제네릭 메뉴로 등록된 서비스 조회와 상세 메뉴 출력의 모듈 작성

## 학과 공용 서비스
### 크롤링 인증 key 값 검증
        if (req.body.admin === functions.config().service_key.admin) {
            . . .
        } else {
            console.error('No have key');
            res.sendStatus(400);
        }
모든 크롤링은 요청자로부터 `Admin key` 값을 body에 포함해 요청되었는지를 확인 후 수행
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
추출 값을 해당 DB에 저장
### 2. 이미지 형태 크롤링 및 DB 처리
                const browser = await puppeteer.launch({
                    // headless: false
                    args: ['--no-sandbox', '--disable-setuid-sandbox', "--disable-gpu", "--disable-dev-shm-usage"]
                });
                const page = await browser.newPage();
                await page.setDefaultNavigationTimeout(0);
                await page.goto(
                    'https://www.sungkyul.ac.kr/sites/computer/index.do',
                    {waitUntil: "domcontentloaded"}
                ); // 학과 메인 페이지 주소로 이동
이미지 경우 해당 년도 신입생 학번에 맞춰 내용과 페이지 주소 자체가 달라지기에

`headless` 브라우저로 학과 메인 페이지 접근 후 해당 이미지 파일이 존재하는 페이지로 이동

                const imgURL = await frame.$eval('#page0', e => e.getAttribute("src"));
                // console.log(imgURL);
                await browser.close();

                await admin
                    .database()
                    .ref('curriculum/')
                    .set({imgURL: imgURL});
이동 후 추출하고자 하는 이미지 DOM에 접근해 이미지 경로를 추출 및 DB에 저장
### 3. 교수진소개 크롤링 및 DB 처리
            axios
                .get('https://www.sungkyul.ac.kr/computer/4123/subview.do') // 교수진 소개 페이지 주소
                .then(async (html) => {
                    const tableCrawling = new Object();
                    // eslint-disable-next-line id-length
                    const $ = cheerio.load(html.data);
                    const tableLength = $(
                        '#menu4123_obj242 > div.profile._fnctWrap > form > ul > li'
                    ).length;
                    // console.log(tableLength);
                    /* 사진, 이름, 정보를 각각 추출 및 DB에 저장*/
                    for (let index = 1; index <= tableLength; index++) {
                        tableCrawling[index] = {
                            'img': $(
                                '#menu4123_obj242 > div.profile._fnctWrap > form > ul > li:nth-child(' +
                                index + ') > div.thumb > div > img'
                            )
                                .attr('src')
                                .replace(/^/, 'https://www.sungkyul.ac.kr'),
                            'name': $(
                                '#menu4123_obj242 > div.profile._fnctWrap > form > ul > li:nth-child(' +
                                index + ') > div.info > dl:nth-child(1) > dd                            '
                            )
                                .text()
                                .trim(),
                            'info': $(
                                '#menu4123_obj242 > div.profile._fnctWrap > form > ul > li:nth-child(' +
                                index + ') > div.info > dl:nth-child(3)'
                            )
                                .text()
                                .replace(/\s/g, "")
                                .split('처')
                                .join('처: ') + $(
                                '#menu4123_obj242 > div.profile._fnctWrap > form > ul > li:nth-child(' +
                                index + ') > div.info > dl:nth-child(4)'
                            )
                                .text()
                                .replace(/\s/g, "")
                                .split('실')
                                .join('실: ')
                                .replace(/^/, '\n')
                        };
                    }
학과 홈페이지에 기재된 교수진 소개 li 개수 만큼 반복문을 수행해

한 교수마다 이름, 사진, 정보를 추출 및 파싱처리

                    await admin
                        .database()
                        .ref('facultyIntroduction/')
                        .set(tableCrawling);
파싱처리 결과 값을 DB에 저장
### 4. 바로가기 작성
    const userAbout = req.body.userRequest.user.properties;
    if (userAbout.isFriend === true) {
        . . .
    } else {
        responseBody = {
            version: "2.0",
            template: {
                outputs: [
                    {
                        simpleText: {
                            text: "🔕 컴공봇 채널 추가부터 하셔야 이용이 가능해요!"
                        }
                    }
                ]
            }
        };
    }
사용자의 카카오 채널 관련 값이 자동으로 body에 저장되어 요청되는만큼

해당 요청문을 이용해 사용자가 채널을 추가했는지 유무 판별부터 수행

    let responseBody;
    const quickReplies = [];
    const messageText = [
        "공지사항 게시판을 조회해줘",
        "새소식 게시판을 조회해줘",
        "자유게시판을 조회해줘",
        "외부IT행사 및 교육 게시판을 조회해줘",
        "공학인증자료실 게시판을 조회해줘",
        "교과과정을 조회해줘",
        "올해 이수체계도를 조회해줘",
        "교수진소개 게시판을 조회해줘"
    ];
    const label = [
        "공지사항",
        "새소식",
        "자유게시판",
        "외부IT행사 및 교육",
        "공학인증 자료실",
        "교과과정",
        "이수체계도",
        "교수진소개"
    ];

    label.forEach((value, index) => {
            quickReplies.push({
                "messageText": messageText[index],
                "action": "block",
                "blockId": functions
                    .config()
                    .service_key
                    .public,
                "label": value
            });
        });

        responseBody = {
            version: "2.0",
            template: {
                outputs: [
                    {
                        simpleText: {
                            text: "💬 원하시는 학과 메뉴를 선택해주세요."
                        }
                    }
                ],
                quickReplies: quickReplies
            }
        };
채널 추가가 완료된 사용자라면 해당 서비스에 접근할 수 있게 끔 바로가기 내용을 작성 및 출력
### 5. 상세 내용 작성
    const userRequest = req.body.userRequest.utterance;
    switch (userRequest) {
        case :
               break;
    }
switch/case 문을 이용해 사용자 요청문 내용을 구별 및 처리를 수행

    async function getData(params) {
        let title = new Array();
        let date = new Array();
        let url = new Array();

        for (let index = 1; index <= 5; index++) {
            await admin
                .database()
                .ref(params)
                .child(index)
                .once('value')
                .then(snapshot => {
                    title.push(snapshot.val().title);
                    date.push(snapshot.val().date);
                    url.push(snapshot.val().url);
                })
                .catch(err => {
                    console.error('Error from public_service getData :', err);
                });
        }
        return [title, date, url];
    }
게시판 조회 경우 조회하고자 하는 게시판 유형 이름을 파라미터로 게시물 이름, 업로드 날짜, 경로를 DB 조회 및 반환 하는 함수를 통해 

아이템 카드 뷰로 응답 출력

    async function getImg(params, index) {
        let imageData;
        // console.log(params, index);

        if (index === null) {
            imageData = await admin
                .database()
                .ref(params)
                .child('imgURL')
                .once('value')
                .then(snapshot => {
                    return snapshot.val();
                })
                .catch(err => {
                    console.error('Error from public_service getImg :', err);
                });
        } else {
            imageData = [];
            await admin
                .database()
                .ref(params)
                .once('value')
                .then(snapshot => {
                    snapshot.forEach(value => {
                        imageData.push(value.val());
                    });
                })
                .catch(err => {
                    console.error('Error from public_service getImg :', err);
                });
        }
        return imageData;
    }
이미지 조회 경우 마찬가지로 조회하고자 하는 이미지 유형 이름을 파라미터로 이미지 경로를 DB 조회 및 반환하는 함수를 통해 이미지 뷰로 응답 출력 하는데

단일 혹은 여러 이미지 출력인지를 추가 파라미터로 구분해 개별 처리

                image = new Array();
                info = new Array();
                name = new Array();

                await admin
                    .database()
                    .ref('facultyIntroduction')
                    .once('value')
                    .then(snapshot => {
                        snapshot.forEach(value => {
                            image.push(value.val().img);
                            info.push(value.val().info);
                            name.push(value.val().name);
                        });
                    });
                // console.log(image, info, name);
                /* DB 데이터 개수 만큼 기본 카드 뷰 블록을 작성 */
                let data = [];
                image.forEach((value, index) => {
                    data.push({
                        "title": name[index],
                        "description": info[index],
                        "thumbnail": {
                            "imageUrl": value,
                            "fixedRatio": true
                        },
                        "buttons": [
                            {
                                "action": "webLink",
                                "label": "상세보기",
                                "webLinkUrl": "https://www.sungkyul.ac.kr/computer/4123/subview.do"
                            }
                        ]
                    });
                    /* 캐러셀 구조로 출력하는데 응답 한번에 최대 출력 횟수가 10인만큼 응답 횟수를 늘려 데이터 전체 출력 */
                    if (data.length === 10 || index === info.length - 1) {
                        items.push({
                            carousel: {
                                "type": "basicCard",
                                "items": data
                            }
                        });
                        data = [];
                    }
                });
                // console.log(items);
                responseBody = {
                    version: "2.0",
                    template: {
                        outputs: items,
                        quickReplies: quickReplies
                    }
                };
                break;
            }
교수진 소개 경우 한 교수마다 이름, 사진, 정보를 DB 조회 및 배열로 저장해 캐러셀 구조의 아이템 카드 뷰로 출력하는데

캐러셀 구조상 한번에 10개의 카드 뷰만 출력되기에 응답 횟수를 늘려 전체 교수진 소개 출력이 가능하게 끔 구현 처리

## 사용자 이메일 인증
사용자 개별 처리 및 보안 문제로 사용자 학교 이메일 주소 인증을 통해 허용된 사용자만 서비스에 접근할 수 있게 끔 설계를 진행
### 1. 사용자 인증 확인


## 학과 개인 서비스
## 설정
## 입력 값 검증 API
## 테스트 코드 작성
- - -
TMI
===
## Cold Start 이슈
## [결제 요금 최적화 이슈](https://stackoverflow.com/questions/63884429/how-to-delete-outdated-firebase-cloud-function-containers-from-gc-storage)