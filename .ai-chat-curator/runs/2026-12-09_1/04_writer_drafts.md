# 게시용 문안 — 2026-12-09

### [1] Claude Tag, 슬랙에서 정식 출시
- 후보: C02
- 유형: 소식
- 도구: Claude
- 원문: https://claude.com/changelog/claude-tag-in-slack-is-generally-available
- 검증: 확인됨(채널 범위 설정은 조직 Owner — 교차 확인 반영)

```kakao
Claude Tag가 베타를 끝내고 정식 출시됐어요. 회사 슬랙 채널에서 Claude를 태그해 일을 맡기는 기능이에요.
태그하면 스레드에 할 일 체크리스트를 올리고, 진행 상황을 갱신하면서 결과를 공유해 줘요.
Team·Enterprise 요금제 전용이고, 조직 관리자(Owner)가 설정하고 쓸 수 있는 채널 범위도 정해요.
12월 7일부터는 관리자가 허용하면 GitHub 저장소 내용을 읽기 전용으로 물어볼 수도 있어요(수정은 안 돼요).
https://claude.com/changelog/claude-tag-in-slack-is-generally-available
```

### [2] ChatGPT 닷(dot)에 전용 메일 주소 — 전달·참조로 일 맡기기
- 후보: C01
- 유형: 소식
- 도구: ChatGPT
- 원문: https://help.openai.com/articles/20001732
- 검증: 확인됨(To·Cc 수신자에게 답장 발송, '순차 제공' 표현 삭제 — 교차 확인 반영)

```kakao
ChatGPT 닷(dot, 대화창을 닫아도 일을 이어 하는 AI 비서)마다 전용 메일 주소가 생겼어요. 메일을 전달하거나 참조(CC)로 넣으면 일을 맡길 수 있어요.
Gmail·Outlook을 연결할 필요 없이 전달받은 메일만 읽어요. Pro·Business에서 쓸 수 있고 Plus는 곧, Enterprise는 관리자가 켜야 해요.
본인이 보낸 메일에만 반응하지만, 내가 받는 사람·참조에 넣은 사람에게는 답장을 보내요.
보내기 전에 수신자를 한 번 확인하고, 민감한 메일은 회사 규정부터 확인한 뒤 전달하세요.
https://help.openai.com/articles/20001732
```

### [3] Claude Enterprise, 회사 기준으로 파일 업로드를 막는 기능(베타)
- 후보: C04
- 유형: 주의할 점
- 도구: Claude
- 원문: https://claude.com/changelog/inference-hooks-check-uploaded-files
- 검증: 확인됨

```kakao
Claude Enterprise에 회사 기준으로 파일 업로드를 막는 기능이 베타로 나왔어요.
마이크로소프트 민감도 라벨이나 파일 내용을 회사 검사 서버가 보고 거부하면, Claude에 저장되기 전에 차단돼요.
기본은 꺼져 있고 Owner가 켠 뒤 회사가 검사 서버를 직접 연결해야 작동해요. 적용 범위는 claude.ai 채팅과 기존 프로젝트예요.
개인·Team 요금제는 해당이 없으니, 올리기 전에 민감한 내용이 있는지 직접 한 번 더 보는 습관은 여전히 필요해요.
https://claude.com/changelog/inference-hooks-check-uploaded-files
```

### [4] 새 모델이 나오면, 예전 결과물을 다시 점검시켜 보기
- 후보: C11
- 유형: 업무 팁
- 도구: Gemini
- 원문: https://www.clien.net/service/board/cm_ai/19303081
- 검증: 부분 확인(Gemini 4 공개는 공식 확인, 성능 향상은 개인 경험담 — 우열 단정 안 함)

```kakao
새 모델이 나왔다면 예전 모델로 만든 결과물을 다시 점검시켜 보는 것도 방법이에요.
한 커뮤니티에서 Gemini 4로 기존 검증 프로그램을 다시 보게 했더니 놓친 부분과 요구사항끼리 부딪히는 곳을 찾았다는 후기가 있었어요(개인 경험담이에요).
지시 예: "처음 보는 검토자 입장에서 빠진 내용과 앞뒤가 안 맞는 부분을 찾아 줘"
Gemini 4는 Google AI Pro·Ultra 구독자 대상이고, 회사 자료는 민감한 내용을 지우고 넣으세요.
https://www.clien.net/service/board/cm_ai/19303081
```

### [5] AI를 각자 쓰는 팀 vs 업무 흐름에 넣은 팀, 여러분은?
- 후보: C10
- 유형: 질문거리
- 도구: 공통
- 원문: https://cloud.watch.impress.co.jp/docs/news/2161834.html
- 검증: 부분 확인(일본 조사임을 명시, 16.7%·42.5%는 비용 절감 지표로 정정, 업무 재설계 수치 삭제 — 교차 확인 반영)

```kakao
일본 대기업에서 AI 도입에 관여하는 관리자 1,003명 조사에서 76.2%는 일이 줄었다고 느꼈지만, 매출이 늘었다는 응답은 4.9%였어요.
비용 절감이 기대 이상이었다는 응답은 개인이 각자 쓰는 곳 16.7%, 사업 전반에 쓰는 곳 42.5%였어요(대표 표본은 아닌 조사예요).
여러분 팀은 AI를 각자 쓰는 편인가요, 팀 업무 흐름에 넣어 쓰는 편인가요?
https://cloud.watch.impress.co.jp/docs/news/2161834.html
```
