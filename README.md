# 루나의 작업 전시 / Luna's gallery

**전시관 보기: [한국어](https://healan.github.io/lans-gallery/) · [English](https://healan.github.io/lans-gallery/en/)**

흩어진 데이터를 한 화면으로 만드는 개발자 Hailan Jin(루나)의 3D 소개 페이지입니다. 스크롤하거나 화살표 키를 누르면 전시관 안을 걸으며 작업을 볼 수 있습니다.

- **NetTill**: 흩어진 시트가 직접 만든 매장 관리 앱의 화면으로 조립됩니다. [직접 써보기](https://healan.github.io/sales-system/#/home) (예시 데이터)
- **프로젝트 네 점**: 제조·물류, 유통·에너지, 금융·통신, 검색·분석
- **세 언어, 2주, 루나의 방**: 일하는 언어, 첫 화면까지의 과정, 지구과학에서 데이터까지 온 이야기
- **연락처**

## English

A 3D introduction to Hailan Jin (Luna), a developer who turns scattered data into one screen. Scroll or use the arrow keys to walk through the gallery.

- **NetTill**: loose spreadsheets assemble into a shop management app I built. [Try the demo](https://healan.github.io/sales-system/en/#/home) (example data)
- **Four projects**: manufacturing, energy, banking and search
- **Languages, Two weeks, Luna's room**: the languages I work in, the steps to a first screen, and my path from earth science to data
- **Contact**

## 로컬에서 보기 / Run locally

HTML과 [three.js](https://threejs.org)로 만들었고 빌드 과정이 없습니다. 아래 명령을 실행한 뒤 http://localhost:8000 을 엽니다. three.js와 글꼴을 받아 오므로 인터넷 연결이 필요합니다.

Built with plain HTML and three.js, with no build step. Run this, then open http://localhost:8000. You need to be online, because three.js and the fonts load from the web.

```bash
python3 -m http.server 8000
```

| 파일 / File | 내용 / Contents |
| --- | --- |
| `index.html` | 한국어판 / Korean version |
| `en/index.html` | 영어판 / English version |
| `shot.js`, `en/shot.js` | NetTill 화면 이미지 / NetTill screenshots |
| `share.jpg`, `en/share.jpg` | 링크 미리보기 이미지 / Link preview images |
