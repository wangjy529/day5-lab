# 5일차 실습 서버 규칙 (scnu-web-svr-01)
## 반드시 지킬 것
- 파일을 수정하기 전에 같은 폴더에 백업본을 만든다. (예: index_before_day5.html)
- 명령을 실행하기 전에 무엇을 하는 명령인지 한국어로 한 줄 설명한다.
- 작업이 끝나면 변경한 파일 목록과 확인 방법을 알려준다.
## 절대 하지 말 것
- /var/www/html/index.html 수정 · 삭제 금지 (2일차에 만든 내 페이지)
- rm -rf, 대량 삭제, 디스크 포맷 금지
- SSH 설정(/etc/ssh), 방화벽, 사용자 계정 · 비밀번호 변경 금지
## 메모 앱 규칙 (Lab 05)
- 화면: /var/www/html/memo.html
- 데이터: 브라우저 localStorage
(키 memo:YYYY-MM-DD · 서버 저장 없음)
- HTML · CSS · JS 한 파일, 외부 라이브러리 없이
- 서버 프로그램 · 패키지 설치 금지
- 기존 파일 수정 전 *_before_day5 백업
- Nginx · ACG · 방화벽 · 포트 변경 금지
