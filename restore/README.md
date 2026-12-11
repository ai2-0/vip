# 복원점 1
회원/관리자 HTML 및 배포 Worker 코드 (모의매매 변경 전).
Cloudflare 기존 Worker vip의 소스 복원 시 restore/worker.js 사용. 기존 Secret bindings (FINNHUB_API_KEY, EULERPOOL_API_KEY)는 유지. 실제 Secret 값은 포함되지 않음.
기존 DB 데이터 전체 백업은 아님. 이후 추가되는 모의매매 저장 테이블은 기존 DB 구조와 분리.
