# 의료광고 위반 점검기 (무료, API 없음)

광고 캡처 → 브라우저에서 OCR → 규칙 기반 점검(① 무심의 광고 ② 환자 유인 ③ 비급여 할인) → 조문·처벌·판례·국민신문고 신고·경찰 출석 예상 질문.
정적 파일 1개(`index.html`)라서 서버·API 키·비용이 필요 없습니다.

## 배포 (GitHub Pages, 무료)
1. GitHub에서 새 저장소를 만들고 `index.html`, `README.md`를 올립니다.
2. 저장소 Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `/ (root)` → Save
3. 1~2분 후 `https://<계정>.github.io/<저장소명>/` 링크가 생성됩니다. 협회 홈페이지 배너에 이 링크를 연결하세요.

## 규칙 수정
`index.html` 안 `점검 규칙` 블록(`const R={...}`)의 키워드와 `PREC`(판례), `QA`(경찰 질문)를 고치면 됩니다.
법제이사 감수 후 반영하세요. 조문·처벌 문구는 `check()` 안에 있습니다.
