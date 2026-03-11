# hime-deeplink

Hi-Me 앱 딥링크 랜딩 페이지

## 라우트

| 경로 | 설명 |
|------|------|
| `/alimtalk?uri={route}` | 카카오 알림톡 버튼 클릭 시 딥링크 |

## 동작

1. 커스텀 스킴으로 앱 실행 시도
   - STG: `hime-stg://?uri=...`
   - PRD: `hime://?uri=...`
2. 1.5초 내 앱 미실행 시 스토어로 이동
   - Android → Play Store
   - iOS → App Store

## 배포

Vercel에 연결된 GitHub 레포에 push하면 자동 배포
# alimtalk-deeplink-test
