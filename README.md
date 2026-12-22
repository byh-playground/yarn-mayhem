# 털실 대소동 · Yarn Mayhem

통통 뛰며 합체하고 분열하는 털실 적을 바늘로 상대하는 횡스크롤 물리 액션 RPG입니다. 맵 곳곳의 균열에서 몰려오는 적을 막고 스탯 트리로 전투 스타일을 성장시킵니다.

**[바로 플레이](https://byh-playground.github.io/yarn-mayhem/)** · [소개 영상](https://byh-playground.github.io/yarn-mayhem/#/showcase) · [BLOOM PLAYGROUND](https://byh-playground.github.io/bloom-world/playground/)

![털실 대소동 · Yarn Mayhem 게임 화면](docs/gameplay.png)

## 주요 특징

- 합체·분열하는 털실 적과 물리 전투
- 바늘 공격과 성장 트리
- 균열에서 등장하는 적의 공세
- 싱글 및 최대 4인 플레이

## 플레이 방법

캐릭터를 움직여 바늘로 적을 공격하고 균열에서 몰려오는 적을 막습니다. 획득한 성장으로 전투 능력을 강화합니다.

PC·모바일 웹 브라우저에서 실행합니다. 온라인 플레이와 최초 외부 의존성 로딩에는 인터넷 연결이 필요합니다.

## 로컬 실행

저장소 루트에서 다음 명령을 실행합니다.

```sh
npm ci
npm run dev
```

터미널에 표시된 주소를 브라우저에서 엽니다. 로컬 개발에서는 원본 HTML과 모듈을 HTTP 서버에서 읽습니다. `npm run check`와 `npm test`를 사용합니다.

## 관련 문서

- [검증 안내](docs/verification.md)
- [외부 자산 및 라이선스 고지](THIRD_PARTY_NOTICES.md)
- [개발 지침](AGENTS.md)
- [이전 README 기록](docs/readme-archive.md)
- [공통 개발 규칙](https://github.com/byh-playground/bloom-reference)

## Pages 배포

[Pages 워크플로](.github/workflows/pages.yml)는 PR과 게시 시 같은 절차로 `_site`를 만듭니다. 고정된 GameKit의 `browser-build.mjs stage _site`로 브라우저 코드와 공통 로더를 패키징하고 `browser-build.mjs verify _site`로 결과물을 검사합니다. 검증을 통과한 산출물만 게시하며 빌드 결과는 소스에 커밋하지 않습니다.
