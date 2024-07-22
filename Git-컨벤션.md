## Commit
#### gitmoji type
- 하나의 커밋에 여러 타입이 존재하는 경우 상위 우선순위의 타입을 사용한다.
- 🐛`:fix:`: 버그 픽스
- ✨`:sparkles:`: 새로운 기능 추가
- ♻️`:recycle:`: 리팩토링 (버그픽스나 기능추가없는 코드변화)
- 📝`:memo:`: 문서만 변경
- 🎨`:art:`: 코드의 의미가 변경 안 되는 경우 (띄어쓰기, 포맷팅, 줄바꿈 등)
- ✅`:white_check_mark:`: 테스트코드 추가/수정
- 🔧`:wrench:`: 구성 파일 추가/삭제
- 📦`:package:`: 컴파일된 파일 추가/삭제
- 🔥`:fire:`: 코드/파일 삭제
- 🔀`:twisted_rightwards_arrows:`: 브랜치 합병
- 💡`:bulb:`: 주석 추가/수정
- ➕`:heavy_plus_sign:`: 의존성 추가
- ➖`:heavy_minus_sign:`: 의존성 제거
- 🔒`:lock:`: 보안 이슈 수정

#### subject
- 중요하고 핵심적인 요소만 간추려서 (항목별로 나열하듯이) 표현
- 마지막에 특수문자를 넣지 않는다. (마침표, 느낌표, 물음표 등)

#### body 
- 본문의 양에 구애받지 않고 최대한 상세히 작성
- “어떻게” 보다는 “무엇을" “왜” 변경했는지 설명한다.


## Naming
#### Branch
- feature/#{issue-number}
예) feature/#1