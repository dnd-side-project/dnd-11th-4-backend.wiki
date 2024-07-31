| No | Description                                  | Method | Endpoint                              | Page                                                  |
|----|----------------------------------------------|--------|--------------------------------------|-------------------------------------------------------|
| 1  | 지도 전체 조회                                    | GET   | /maps                       | 지도전체조회                                              |
| 2  | 기록하기                                      | POST   | /maps/memos/{user_id} |                     지도전체조회 -> 지도선택 -> 기록하기                            |
| 3  | 기록 전체 조회                                   | GET    | /maps/history/{user_id}       | 지도전체조회 -> 기록                                       |
| 4  | 방문기록 수정                                   | PUT    | /maps/history/{user_id}/{record_id}          | 지도전체조회 -> 기록  → 수정                       |
| 5  | 방문기록 삭제                                  | DELETE   | /maps/history/{user_id}/{record_id}                      | 지도전체조회 -> 기록  → 삭제                                        |
| 6  | 기록 단건 조회                             | GET    | /maps/history/{user_id}/{record_id}        | 지도전체조회 -> 기록  → 조회 |
| 7  | 마이페이지                      | GET    | /mypages/{user_Id}         | 지도전체조회 -> 마이페이지                                                    |
