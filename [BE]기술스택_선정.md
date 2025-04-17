[1] 게시글 작성 → DB 저장
[2] 좋아요 클릭 → DB 반영 + Redis ZINCRBY
[3] 랭킹 요청 → Redis에서 ZREVRANGE → ID 목록 → DB에서 정보 조회
[4] 주차 변경 시 → Redis 키 변경
[5] 주간 랭킹 마감 시 → DB 백업
