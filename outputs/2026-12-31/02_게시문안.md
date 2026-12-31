# 게시용 문안 — 2026-12-31

### [1] Claude '저장된 로그인' 베타, 켜기 전에 알아 둘 점
- 후보: C01
- 유형: 주의할 점
- 도구: Claude
- 원문: https://claude.com/changelog/saved-logins-for-browser-tasks
- 검증: 확인됨

```kakao
Claude에 사이트 로그인을 맡기는 베타 기능이 미국부터 차례로 열리는 중이에요. 한국에서는 아직 못 써요 🔐
대상은 개인 유료 요금제(Pro·Max·Ultra)예요. 나중에 쓰게 되면 승인 방식부터 보세요.
기본은 로그인할 때마다 지문·얼굴 인식 같은 기기 잠금 해제(패스키)로 승인해요. '항상 허용'을 고르면 Anthropic이 저장된 비밀번호를 열 수 있는 키를 갖게 돼요.
저장한 로그인을 지워도 이미 로그인된 사이트에서 로그아웃되지는 않아요.
업무용 계정을 맡겨도 되는지는 사내 보안 규정을 먼저 확인해 두면 좋아요.
https://claude.com/changelog/saved-logins-for-browser-tasks
```

### [2] "Claude 데스크톱 앱이 기기 정보를 모았다"는 이야기
- 후보: C02
- 유형: 팩트체크
- 도구: Claude
- 원문: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
- 검증: 부분 확인

```kakao
"Claude 데스크톱 앱이 기기 정보를 모았다"는 이야기, 확인했어요 🔍
12월 15~27일에 대량 생성·재판매 계정을 찾는 테스트가 있었고, 대상은 개인 계정(무료 포함) 10% 미만이에요.
Anthropic은 알아볼 수 없게 바꾼 PC 고유 번호와 보안·네트워크 설정 등을 모았고 대화·문서는 읽지 않았다고 해요. 코드 범위가 필요 이상으로 넓었다고 인정했죠.
테스트는 끝났고 Team·Enterprise는 제외예요. 회사 PC에서 쓴 개인 계정은 포함됐을 수 있어요.
기본 배포판은 20.3155.2부터 코드가 빠졌으니 업데이트하세요.
https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
```

### [3] 평범한 업무 요청인데 AI가 거절한 적 있나요?
- 후보: C03
- 유형: 질문거리
- 도구: ChatGPT, Claude, Gemini
- 원문: https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
- 검증: 확인됨

```kakao
평범한 업무 요청인데 AI가 "도와드릴 수 없어요"라고 한 적 있나요? 🤔
12월에 ChatGPT·Claude·Gemini 모두 인터넷 뱅킹·메신저 등을 지키는 암호화 기술을 뚫는 용도를 막는 기준을 넣었어요.
Gemini에서 보안 검토 같은 방어 업무는 계속 할 수 있어요. 다만 구글은 이런 보안 관련 요청에서 불필요한 거절이 가끔 생길 수 있다고 했어요.
① 목적을 더 설명하고 다시 요청 ② 다른 도구 사용 ③ 그냥 직접 처리
AI가 거절하면 여러분은 몇 번인가요?
https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
```
