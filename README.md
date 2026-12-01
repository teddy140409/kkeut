# 끝말잇기 · 오목 · 체스 온라인

아무 브라우저에서나 로그인 없이 바로 하는 웹게임 모음이에요. 서버 설정도 필요 없어요.

- 끝말잇기: https://teddy140409.github.io/kkeut/
- 오목: https://teddy140409.github.io/kkeut/#omok
- 체스: https://teddy140409.github.io/kkeut/#chess

첫 화면 위쪽에서 끝말잇기 / 오목 / 체스를 골라요.

## 끝말잇기

- **컴퓨터와 대결**: 쉬움·보통·어려움(한방단어 노림), 제한 시간 10~30초
- **친구와 온라인**: 숫자 4자리 방 코드로 2~8명 실시간 대결. 닉네임만 정하면 돼요
- **한 기기에서 같이**: 휴대폰 하나를 돌려 가며 2~6명
- **사전 검사**: 국립국어원 표준국어대사전에 있는 명사(약 27만 개)만 인정해요. 없는 말은 "사전에 없는 낱말이에요"라고 거절해요

## 오목

- **컴퓨터와 대결**: 쉬움·보통·어려움, 흑(먼저)·백(나중) 선택, 무르기
- **친구와 온라인**: 방 코드로 두 사람이 대결, 나머지는 관전. 한 수 제한 시간 20·30·60초, 판마다 흑백 교대
- **한 기기에서 둘이**: 화면 하나로 번갈아 두기
- **쌍삼 금지** 켜고 끄기 (다섯을 만드는 수는 예외)

## 체스

- **컴퓨터와 대결**: 쉬움·보통·어려움, 백(먼저)·흑(나중) 선택, 무르기, 판 뒤집기
- **친구와 온라인**: 방 코드로 두 사람이 대결, 나머지는 관전. 한 수 제한 30초~5분, 판마다 백흑 교대. 받은 수는 모두 규칙 검사 후 반영
- **한 기기에서 둘이**: 화면 하나로 번갈아 두기 (차례마다 판 돌리기 선택)
- 캐슬링·앙파상·프로모션(퀸·룩·비숍·나이트 선택), 체크메이트·스테일메이트·기물 부족·3회 반복·50수 규칙

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 끝말잇기·오목·체스 (화면, 게임 로직, 컴퓨터용 단어장, 체스 컴퓨터) |
| `lib/chess.js` | 체스 규칙 판정 라이브러리 [chess.js](https://github.com/jhlywa/chess.js) 1.4.0 (BSD-2-Clause, `lib/chess.js.LICENSE.txt`) |
| `omok.html` | 예전 오목 주소를 `index.html#omok`으로 넘겨 주는 파일 |
| `words.txt` | 사전 검사용 낱말 목록 (표준국어대사전 명사·명사구 272,785개) |
| `firebase-config.js` | (선택) 회원가입·랭킹을 켤 때만 채우는 설정. 비워 두면 그 기능만 숨겨져요 |
| `database.rules.json` | (선택) 위 기능을 켤 때 쓰는 Firebase 보안 규칙 |

## 올리는 방법 (GitHub Pages)

1. GitHub에서 **Public** 저장소를 만들고 위 파일들을 올려요 (*Add file → Upload files*).
2. 저장소 *Settings → Pages* → Source: **Deploy from a branch**, Branch: **main** / **(root)** → Save
3. 1~2분 뒤 `https://<아이디>.github.io/<저장소 이름>/` 에서 열려요.

`index.html`과 `words.txt`는 꼭 같은 폴더에 있어야 해요. 파일을 그냥 더블클릭해서 열면 사전을 못 불러와요. 반드시 위처럼 웹에 올려서 여세요.

## 온라인 대결은 어떻게 돌아가나요

무료 공개 실시간 서버 두 곳(EMQX `broker.emqx.io`, HiveMQ `broker.hivemq.com`)에 동시에 연결해요. 한쪽이 안 되면 다른 쪽으로 이어져요. Claude나 다른 회사 계정은 필요 없어요.

- 공개 서버라서 방에서 오가는 단어와 닉네임은 다른 사람도 볼 수 있어요. 개인정보는 닉네임에 쓰지 마세요.
- 학교·회사 와이파이는 이런 서버 연결을 막기도 해요. 그럴 땐 휴대폰 데이터로 해 보세요.
- 무료 공개 서버라 가끔 느리거나 잠깐 끊길 수 있어요.

## (선택) 회원가입·랭킹 켜기

아이디·비밀번호 회원가입과 랭킹은 Firebase가 있어야 해요. `firebase-config.js`를 비워 두면 이 기능만 숨겨지고 나머지는 다 돼요. 켜려면:

1. [Firebase 콘솔](https://console.firebase.google.com)에서 프로젝트를 만들어요.
2. *Authentication → 로그인 방법*에서 **이메일/비밀번호**를 켜요.
3. *Realtime Database*를 만들고(위치: 싱가포르), *규칙* 탭에 `database.rules.json` 내용을 붙여 넣고 게시해요.
4. *프로젝트 설정 → 내 앱 → 웹 앱 추가*에서 나오는 `firebaseConfig` 값을 `firebase-config.js`에 붙여 넣어요 (`databaseURL` 포함).
5. *Authentication → 설정 → 승인된 도메인*에 `<아이디>.github.io`를 추가해요.

## 출처

- 낱말 목록: 국립국어원 「표준국어대사전」 (https://stdict.korean.go.kr), [spellcheck-ko/korean-dict-nikl-stdict](https://github.com/spellcheck-ko/korean-dict-nikl-stdict) 배포본에서 명사 표제어만 뽑음. 크리에이티브 커먼즈 저작자표시-동일조건변경허락 2.0 대한민국 라이선스(CC BY-SA 2.0 KR). 그래서 `words.txt`도 같은 라이선스를 따라요.
- 실시간 통신: [MQTT.js](https://github.com/mqttjs/MQTT.js) (MIT)
- 체스 규칙: [chess.js](https://github.com/jhlywa/chess.js) (BSD-2-Clause)
