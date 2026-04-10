# QR 코드 생성기

설치도, 빌드도 필요 없는 단일 파일 QR 코드 생성기입니다. 브라우저에서 바로 실행됩니다.

## 데모

> `index.html`을 브라우저로 열면 바로 사용할 수 있습니다.

또는 GitHub Pages에 올려 URL로 공유할 수 있습니다.

## 기능

- 텍스트 또는 URL로 QR 코드 생성
- 크기 조절 (128px – 512px)
- 오류 정정 수준 선택 (L / M / Q / H)
- 전경색·배경색 커스터마이징
- PNG 및 SVG 형식으로 저장
- 단축키: `Ctrl+Enter` / `Cmd+Enter` 로 생성
- 라이트 / 다크 모드 자동 대응

## 사용 방법

### 방법 A — 로컬 파일

1. `index.html` 다운로드
2. 브라우저로 열기

### 방법 B — GitHub Pages

1. 이 저장소를 포크
2. **Settings → Pages** 로 이동
3. 소스 브랜치를 `main` 으로 설정 후 저장
4. `https://<사용자명>.github.io/<저장소명>/` 으로 접속

## 오류 정정 수준

| 수준 | 복원 가능 비율 | 권장 용도 |
|------|--------------|----------|
| L | 7% | 화면 표시용 |
| M | 15% | 일반 용도 (기본값) |
| Q | 25% | 인쇄물 |
| H | 30% | 로고 삽입 시 |

수준이 높을수록 QR 코드 패턴이 촘촘해지지만, 일부가 손상되거나 가려져도 인식됩니다.

## 요구 사항

[qrcodejs](https://github.com/davidshimjs/qrcodejs) 라이브러리를 CDN에서 불러오기 때문에 처음 실행 시 인터넷 연결이 필요합니다. 완전한 오프라인 환경에서 사용하려면 `qrcode.min.js`를 같은 경로에 다운로드한 후 파일 내 `<script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>`를 `<script src="qrcode.min.js"></script>`로 수정해 주세요.

## 라이선스

이 소프트웨어는 퍼블릭 도메인으로 공개되어 있습니다. 출처 표기 없이 자유롭게 사용, 수정, 배포할 수 있습니다. 자세한 내용은 [UNLICENSE](./LICENSE) 를 참고하세요.
