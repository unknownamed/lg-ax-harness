# LG AX · 상품기획 결과를 읽는 개발 도구

상품기획 에이전트가 저장한 결과에는 제안 문장, 고객 후기, 제품 기능, 수정 이력이 함께 들어 있습니다. 이 개발 도구는 저장된 세션에서 정보를 읽어 기획자가 볼 웹 화면과 보고서로 만듭니다.

첫 화면에서 제안을 읽고 근거를 펼치면 어느 후기와 제품 자료에 연결됐는지 확인할 수 있습니다. 보고서 보기에서는 같은 결과가 공유·인쇄하기 좋은 문서로 바뀝니다.

<a href="https://cdn.jsdelivr.net/gh/unknownamed/lg-ax-harness@37367cbcb7f7653b5f791a2d7ba3df6fc4e5327f/docs/demo/walkthrough.mp4"><img src="docs/demo/walkthrough.gif" width="700" alt="저장·내보내기 코드에서 생성한 합성 시험 자료 · 기획 화면, 근거, 보고서"></a>

[시연 영상 재생 · MP4](https://cdn.jsdelivr.net/gh/unknownamed/lg-ax-harness@37367cbcb7f7653b5f791a2d7ba3df6fc4e5327f/docs/demo/walkthrough.mp4) · 저장·내보내기 코드에서 생성한 합성 시험 자료 · 기획 화면, 근거, 보고서

## 생성된 파일에서 검토 화면까지

| 확인할 부분 | 볼 수 있는 내용 |
| --- | --- |
| [뷰어 사용 문서](web/prototypes/visual-viewer/README.md) | 로컬에서 결과물을 열어 보는 방법 |
| [뷰어 구현](web/prototypes/visual-viewer) | 결과물 수집, 화면 생성, 뷰어 실행 코드 |
| [황대겸의 뷰어 제안 PR #7](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-harness/pull/7) | 제안 당시의 구현과 검토 기록. 이 PR은 병합 없이 종료됐습니다. |

에이전트를 사용하려면 [제품 사용설명서](docs/contracts/judge-test.md)에서 첫 질문부터 결과 읽기까지 확인할 수 있습니다. [해커톤 프로젝트](https://github.com/unknownamed/lg-ax-2026) · [배포 저장소](https://github.com/unknownamed/lg-ax-agent)

## 시연에 사용한 데이터

[뷰어 검증 코드](tests/web/test_visual_viewer.py)에서 냉장고 예시를 저장하고 내보낸 뒤, [화면 생성기](web/prototypes/visual-viewer/build_view.py)로 `index.html`과 `view-data.js`를 만들었습니다. 두 파일을 같은 폴더에 두고 `index.html`을 열면 영상과 같은 방식으로 결과를 읽을 수 있습니다. 제안·후기·기능은 테스트용 합성 자료입니다.

황대겸은 CLI 결과물의 표·그림·HTML을 로컬에서 한 화면으로 검토하는 뷰어를 제안했습니다.

[팀 원본 저장소](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-harness) · [기존 팀 README](https://github.com/unknownamed/lg-ax-harness/blob/c4b55318a9f63fb7c992a57469b88f502e00e99a/README.md)
