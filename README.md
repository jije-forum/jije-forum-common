# JIJE Forum (지제포럼) 공통 자료실

> **🔗 지제포럼 AX 허브 바로가기: [https://jije-ax-hub.pages.dev/m/](https://jije-ax-hub.pages.dev/m/)** (회원 공간, 회원 이메일 로그인 필요)
> 공개 소개 페이지: [https://jije-ax-hub.pages.dev](https://jije-ax-hub.pages.dev)

## 지제포럼 소개

지제포럼은 경영지도사·기술지도사가 중심이 되어 AI로 중소기업 업무를 자동화하는 방법을 함께 공부하는 학습 커뮤니티입니다.
Claude, Google AppSheet, Apps Script 등을 활용해 엑셀 기반 재무·원가·KPI 업무를 실제 기업 사례로 풀어 왔으며, **66회의 정기 스터디**로 쌓은 신뢰를 바탕으로 기업의 작은 일부터 AX(AI 전환)를 함께 실행합니다.

## 연구·프로젝트 소개: 스몰태스크 AX 연구·프로젝트단

| 구성 | 내용 |
|---|---|
| 공통엔진 연구회 | BI·수익분석, 이상탐지, 콘텐츠생성·챗봇, 수요예측. 엔진별 표준 패키지를 만듭니다. |
| 업종 프로젝트 셀 | 유통·리테일, 물류·창고. 업종 리드와 연구회 회원이 현장에 적용합니다. |
| 과제 카탈로그 | 업종 × 공통엔진 × 난이도로 정리한 작은 과제 목록. 쉬운(하) 과제부터 시작합니다. |
| 사례와 PMO | 적용 사례를 카드로 쌓고, PMO 데스크가 과제 접수·매칭·품질을 관리합니다. |

진행 중인 프로젝트 예: AppSheet 재고관리 프로젝트 (프로젝트1팀)

## 이 저장소는

AI·AppSheet·Apps Script 등을 활용한 중소기업 업무 자동화(AX) 교안, 강의자료, 프로젝트 산출물, 사례를 모으는 **공개 교육자료 저장소**입니다.

## JIJE Forum 저장소 구조

자료는 이 공개 저장소와, 회차·프로젝트별 **비공개 저장소**로 나눠 관리합니다. 비공개 저장소는 해당 팀 멤버에게만 열립니다. 회차·프로젝트 목록은 [지제포럼 AX 허브](https://jije-ax-hub.pages.dev/)의 '오프 교육' 메뉴에서도 볼 수 있습니다.

| 저장소 | 공개 | 누가 보나요 | 용도 |
|---|---|---|---|
| [jije-forum-common](https://github.com/jije-forum/jije-forum-common) | 공개 | 누구나 | 포럼 소개, 공통교안, 템플릿, 사례 |
| [lecture-66](https://github.com/jije-forum/lecture-66) | 비공개 | School 66기 (읽기), Expert, 운영진 | 66회차 오프 교육 자료 |
| [proj-appsheet-inventory](https://github.com/jije-forum/proj-appsheet-inventory) | 비공개 | 프로젝트1팀 (쓰기), Expert, 운영진 | AppSheet 재고관리 프로젝트 |
| [jije-forum-template](https://github.com/jije-forum/jije-forum-template) | 비공개 | 운영진, Expert | 새 회차·프로젝트 저장소 템플릿 |

새 회차는 `lecture-NN` + `school-NN` 팀, 새 프로젝트는 `proj-<영문이름>` + `project-N` 팀으로 템플릿에서 만듭니다. 끝난 저장소는 보관(Archive)합니다.

## 폴더 안내

| 폴더 | 내용 | 주 작성자 |
|---|---|---|
| `01_공통교안/` | 커리큘럼, 기초 교안 | Expert |
| `02_강의자료/NN회차/` | 정기모임 회차별 발표·실습 자료 (현재 66회차) | Expert |
| `03_프로젝트/<프로젝트명>/` | 프로젝트팀 산출물 (예: AppSheet 재고관리) | 각 프로젝트팀 |
| `04_사례연구/` | 실제 기업 적용 사례 (기업 정보는 익명화) | 전체 |
| `05_템플릿/` | 엑셀·AppSheet·문서 템플릿 | 전체 |
| `99_참고자료/` | 외부 링크, 참고 문헌 | 전체 |

## 팀과 권한

| 팀 | 이 저장소 권한 | 할 수 있는 일 |
|---|---|---|
| 운영진 | Admin | 설정, 팀·권한 관리 |
| Expert (강사) | Maintain | 자료 등록·수정, PR 승인 |
| 프로젝트 / 프로젝트1·2·3팀 | Write | 자기 프로젝트 폴더에 직접 올리기 |
| School (수강생) / 회차별 school-NN (예: school-66) | Triage | 이슈(질문·요청) 작성·분류, PR 제안 |

저장소가 공개이므로 GitHub 계정이 있으면 누구나 **읽기와 다운로드**가 가능합니다.

## 권한 요청 방법

1. GitHub 계정을 만듭니다 (https://github.com/signup).
2. [Issues → New issue → 「팀 가입/권한 요청」](https://github.com/jije-forum/jije-forum-common/issues/new/choose) 양식에 GitHub 아이디, 이름, 소속 회차 또는 프로젝트를 적어 제출합니다.
3. 운영진이 확인 후 해당 팀에 초대합니다. 이메일로 온 초대를 **수락**하면 끝입니다.

## 자료를 올리는 방법

[CONTRIBUTING.md](CONTRIBUTING.md)를 참고하세요.

## 라이선스

별도 표시가 없는 자료는 [CC BY 4.0](LICENSE)으로 공개합니다. 출처(JIJE Forum 및 작성자)를 밝히면 자유롭게 공유·변경할 수 있습니다.
기업 고객 자료, 개인정보, 유료 교재 원문은 **올리지 마세요.**
