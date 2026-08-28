# 배차 관리 (PWA)

설치형 웹앱(PWA). GitHub Pages 무료 호스팅으로 배포하고, 휴대폰 홈화면에 추가하면 앱처럼 실행됩니다.

## 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 앱 본체 (원본 `dispatch-app.html` + 매니페스트/서비스워커 연결) |
| `manifest.webmanifest` | 앱 이름·아이콘·전체화면 설정 |
| `sw.js` | 오프라인 캐시. **앱 수정 시 `VERSION` 값을 올릴 것** |
| `icons/` | 앱 아이콘 (192/512/마스커블/애플) |
| `.nojekyll` | GitHub Pages Jekyll 처리 비활성화 |

## 배포 (최초 1회)

1. GitHub에서 새 저장소 생성 (예: `dispatch-app`, **Public**)
2. 이 폴더에서:

```bash
git remote add origin https://github.com/<아이디>/dispatch-app.git
git branch -M main
git push -u origin main
```

3. 저장소 → **Settings → Pages** → Source: `Deploy from a branch`, Branch: `main` / `/ (root)` → Save
4. 1~2분 뒤 `https://<아이디>.github.io/dispatch-app/` 접속

## 업데이트

```bash
# 원본을 고쳤다면 index.html에 다시 반영한 뒤
# sw.js의 VERSION을 v1 → v2 로 변경
git add -A && git commit -m "update" && git push
```

사용자는 앱을 다시 열면 자동으로 새 버전으로 갱신됩니다.

## 참고

- 데이터는 각 기기의 `localStorage`에 저장됩니다. 기기 간 공유·서버 백업은 없습니다.
- OCR 엔진(tesseract.js)은 CDN에서 받아오므로 **첫 OCR 실행에는 인터넷이 필요**합니다.
  그 외 화면·입력·조회는 오프라인에서 동작합니다.
- 저장소를 Private으로 두려면 GitHub Pages는 유료(Pro) 요금제가 필요합니다.
  무료로 쓰려면 Public 저장소로 두거나, Cloudflare Pages를 사용하세요.
