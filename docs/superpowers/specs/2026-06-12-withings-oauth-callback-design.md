# Withings OAuth 콜백 페이지 설계

날짜: 2026-06-12

## 목적

Withings 개발자 포털의 "REGISTERED URLS" 항목(OAuth2 콜백 URL, 데이터 알림 URL)에
등록할 HTTPS 엔드포인트를 GitHub Pages로 제공한다. 개발 단계에서 OAuth2 인증 코드를
화면에서 확인하고 복사할 수 있어야 한다.

## 구성

- 저장소: `keonseoklee/withings-oauth` (public), GitHub Pages를 main 브랜치 루트에서 서빙
- 등록 URL: `https://keonseoklee.github.io/withings-oauth/`
  - OAuth2 콜백 URL과 데이터 알림 URL 양쪽에 동일하게 등록
- 페이지: `index.html` 단일 파일 (바닐라 HTML/CSS/JS, 빌드 없음)

## 페이지 동작

URL 쿼리 파라미터에 따라 세 가지 상태를 표시한다.

| 상태 | 조건 | 표시 내용 |
|------|------|-----------|
| 코드 수신 | `?code=...` 존재 | 인증 코드 + 복사 버튼, `state` 값(있을 때), 30초 유효기간 안내 |
| 인증 에러 | `?error=...` 존재 | `error`, `error_description` 내용 |
| 대기 | 파라미터 없음 | 엔드포인트 정상 동작 안내 |

- 파라미터 값은 XSS 방지를 위해 `textContent`로만 삽입한다.
- 복사 버튼은 `navigator.clipboard` 사용 (GitHub Pages는 HTTPS라 동작).

## 제약 및 비고

- GitHub Pages는 정적 호스팅이므로 데이터 알림(POST) 수신·처리는 불가능하다.
  등록 시 Withings의 HEAD 검증은 통과하므로 등록 용도로는 충분하다.
- 토큰 교환(client secret 필요)은 공개 페이지에서 할 수 없으므로 로컬 스크립트 등에서 수행한다.

## 검증

1. 로컬: `?code=test123` / `?error=access_denied` / 파라미터 없음 세 상태 렌더링 확인
2. 배포 후: 등록 URL이 GET·HEAD 모두 200 응답하는지 확인
