# LG AX · 상품기획 결과를 읽는 개발 도구

상품기획 에이전트가 저장한 결과에는 제안 문장, 고객 후기, 제품 기능, 수정 이력이 함께 들어 있습니다. 이 개발 도구는 저장된 세션에서 정보를 읽어 기획자가 볼 웹 화면과 보고서로 만듭니다.

첫 화면에서 제안을 읽고 근거를 펼치면 어느 후기와 제품 자료에 연결됐는지 확인할 수 있습니다. 보고서 보기에서는 같은 결과가 공유·인쇄하기 좋은 문서로 바뀝니다.

<img src="docs/demo/walkthrough.gif" width="700" alt="저장·내보내기 코드에서 생성한 합성 시험 자료 · 기획 화면, 근거, 보고서">

[시연 영상 재생 · MP4](https://cdn.jsdelivr.net/gh/unknownamed/lg-ax-harness@37367cbcb7f7653b5f791a2d7ba3df6fc4e5327f/docs/demo/walkthrough.mp4) · 저장·내보내기 코드에서 생성한 합성 시험 자료 · 기획 화면, 근거, 보고서

## 냉장고 사례를 읽는 순서

먼저 상품 제안 한 건을 고릅니다. 근거를 펼치면 고객 후기에서 나온 불편과 제품 정보에 적힌 기능을 대조할 수 있습니다. 마지막으로 보고서에서 같은 제안이 어떤 근거와 함께 정리됐는지 확인합니다.

이 흐름은 팀이 만든 [상품기획 작업실](https://github.com/unknownamed/lg-ax-2026)의 결과를 검토하는 단계입니다. 시연에는 냉장고 합성 세션을 직접 저장·내보내기 한 뒤 생성한 HTML과 데이터 파일을 사용했습니다.

## 생성된 파일에서 검토 화면까지

| 확인할 부분 | 볼 수 있는 내용 |
| --- | --- |
| [뷰어 사용 문서](web/prototypes/visual-viewer/README.md) | 로컬에서 결과물을 열어 보는 방법 |
| [뷰어 구현](web/prototypes/visual-viewer) | 결과물 수집, 화면 생성, 뷰어 실행 코드 |
| [황대겸의 뷰어 제안 PR #7](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-harness/pull/7) | 제안 당시의 구현과 검토 기록. 이 PR은 병합 없이 종료됐습니다. |

에이전트를 사용하려면 [제품 사용설명서](docs/contracts/judge-test.md)에서 첫 질문부터 결과 읽기까지 확인할 수 있습니다. [해커톤 프로젝트](https://github.com/unknownamed/lg-ax-2026) · [배포 저장소](https://github.com/unknownamed/lg-ax-agent)

## 제안 한 줄을 읽고 그 근거까지 돌아가는 법

상품기획안에서 냉장고의 기능을 개선하자는 문장을 발견했다고 해보겠습니다. 검토자가 다음에 알아야 할 것은 어떤 고객 후기가 개선의 근거인지, 제품에 이미 비슷한 기능이 있는지입니다. 뷰어는 같은 저장 세션에서 제안과 근거를 꺼내 한 번의 검토에서 대조할 수 있게 합니다.

시연에는 합성 냉장고 사례를 사용했습니다. 먼저 세션과 결과를 저장하고 내보낸 뒤, 화면 생성기가 정적 HTML과 데이터 파일을 만듭니다. `index.html`은 표시를 담당하고 `view-data.js`는 그 결과에 해당하는 데이터를 제공합니다. 결과를 전달할 때 두 파일을 함께 보관해야 다른 환경에서도 같은 사례를 읽을 수 있습니다. [저장과 내보내기 검증](tests/web/test_visual_viewer.py) · [화면 생성기](web/prototypes/visual-viewer/build_view.py)

황대겸이 제안한 로컬 뷰어의 검토 경위도 확인할 수 있습니다. 이 제안 PR은 병합 없이 종료됐습니다. 위 포크의 합성 자료 시연과 팀이 채택한 변경 이력을 구분하는 근거입니다. [팀의 뷰어 제안 PR #7](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-harness/pull/7)

## 시연에 사용한 데이터

[뷰어 검증 코드](tests/web/test_visual_viewer.py)에서 냉장고 예시를 저장하고 내보낸 뒤, [화면 생성기](web/prototypes/visual-viewer/build_view.py)로 `index.html`과 `view-data.js`를 만들었습니다. 두 파일을 같은 폴더에 두고 `index.html`을 열면 영상과 같은 방식으로 결과를 읽을 수 있습니다. 제안·후기·기능은 테스트용 합성 자료입니다.

황대겸은 CLI 결과물의 표·그림·HTML을 로컬에서 한 화면으로 검토하는 뷰어를 제안했습니다.

[팀 원본 저장소](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-harness) · [기존 팀 README](https://github.com/unknownamed/lg-ax-harness/blob/c4b55318a9f63fb7c992a57469b88f502e00e99a/README.md)
