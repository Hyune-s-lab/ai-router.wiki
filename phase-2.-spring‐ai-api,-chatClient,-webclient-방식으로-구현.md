- chat api 는 provider 의 응답이 by-pass 되는 spring-ai api 방식으로 지원 됩니다.
- 비교를 위해 타 구현 방식도 api 로 구현 하였습니다.

```http request
### openai spec chat api By spring-ai
POST /api/chat/completions/spring-ai

### openai spec chat api By chatClient
POST /api/chat/completions/chatClient

### openai spec chat api By webclient
POST /api/chat/completions/webclient
```