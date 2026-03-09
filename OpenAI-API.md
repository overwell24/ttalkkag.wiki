## API 공식 문서 
[OpenAI developer platform](https://platform.openai.com/docs/quickstart?language-preference=python)

## API Key 발급
[api-keys](https://platform.openai.com/api-keys) 

<img width="1200" alt="스크린샷 2024-09-23 오후 5 55 44" src="https://github.com/user-attachments/assets/e7cef9b0-5e49-4640-8870-86c178e2d573">

## 의존성 패키지 설치
```bash
pip install openai
```

## Chat Completions

### 모델 종류
- gpt-3.5-turbo
- gpt-4
- gpt-4-turbo
- gpt-4o-mini
- gpt-4o

### 메세지 역할
- System:모델에게 대화의 규칙과 맥락을 설정
- User:사용자의 질문이나 요청
- Assistant: 모델이 사용자의 요청에 따라 제공하는 응답

### 테스트 코드
```python
import openai

# API 키 설정 
openai.api_key = ''

response = openai.ChatCompletion.create(
    model="gpt-3.5-turbo",  # 사용할 모델 지정
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},  # 시스템 메시지
        {"role": "user", "content": "안녕하세요, 오늘 날씨 어때요?"}  # 사용자 입력 메시지
    ]
)

print(response['choices'][0]['message']['content'])
```



