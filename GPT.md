GPT를 사용해 프로젝트를 진행하던 중 입력 토큰 제한 문제가 발생했다. <br/>
문제 해결 방법을 찾던 중 RAG 기술로 토큰 제한 문제를 해결할 수 있다는 사실을 알게 되었다. <br/>
하지만 RAG 기술을 이해하기 위해서는 GPT의 동작 원리에 대한 기본적인 이해가 필수적이라는 것을 깨달았다. <br/>
그래서 이번 문서에서는 GPT가 무엇인지, 어떻게 작동하는 지를 정리해보고자 한다.
 
---
## GPT란 무엇인가? 
- GPT 는 그 이름에서 알 수 있듯이, Generative (생성하는) Pre-trained (사전 학습된) Transformer (트랜스포머) 이다.
- OpenAI에서 개발한 자연어 처리(NLP) 모델이다.

### 1. Generative 
- 한 단어 (정확히는 토큰) 가 들어오면 다음에 올 적절한 토큰을 생성하는 언어 모델
- ex) "오늘" 이라는 단어가 GPT 모델에 Input으로 들어가면, GPT는 "날씨가" 같은 뒤에 올 적절한 단어를 Output으로 내보내는 것
<img width="70%" src="https://github.com/user-attachments/assets/ae000f5a-42e7-4e60-89b8-a6d4f5aff94e"> 

### 2. Pre-trained
- 특정 작업에 대한 세부적인 학습을 시작하기 전에 대규모의 데이터셋을 사용하여 미리 학습되었다는 의미
- 사전 학습된 모델은 일반적인 언어적 지식이 축적되어 있어, 적은 양의 데이터로도 특정 작업에 맞춰 효과적으로 작동 (few-shot 학습 유리)

### 3. Transformer
#### Transformer 란?
- Transformer는 2017년 Google의 연구팀이 발표한 논문 **Attention is All You Need**에서 처음 소개된 신경망 아키텍처
- 주로 자연어 처리 작업에 사용되며, 인코더-디코더 구조를 기반으로 하고 있다.

#### Transformer 구성요소
- Self-Attention
  - 입력 시퀀스의 각 단어가 다른 단어와의 관계를 평가할 수 있도록 해 주는 메커니즘
  - 주어진 Query에 대해 모든 Key와의 유사도를 구하고 이후 해당 유사도를 가중치로 하여 Value에 반영해주는 방법

#### Transformer 구조
- RNN을 사용하지 않고 Attention만을 사용한 구조
- GPT는 transformer에서 Encoder구조와 Encoder에서 넘어오는 데이터를 사용하는 구조가 사라진 형태
<img width="70%" src="https://github.com/user-attachments/assets/5832dfbb-261e-4df1-8a5f-f30607e73cc8"> 

## GPT 뜯어 보기
## input 
<img src="https://github.com/user-attachments/assets/503f028b-fbbd-4091-b77a-8f0fc99e1c94"> 

### 1. Tokenization
- 텍스트를 토큰(token)으로 변환하는 과정 ( 토큰화 -> 인코딩 )
- 토큰화: 주어진 문장을 단어, 서브워드, 또는 문자 단위로 나누는 과정
- 인코딩: 각 토큰은 고유한 정수 ID로 변환된다.
<img width="70%" src="https://github.com/user-attachments/assets/ca527f42-b01c-46ce-8386-d243c08855b3">

### 2. Input Ids & Label Ids
- Input Ids: 입력 문장 또는 문서의 각 토큰에 해당하는 정수 ID로 이루어진 배열
- Label Ids: 지도 학습을 수행할 때, 주어진 입력에 대한 정답 레이블을 나타내는 정수 ID 배열
<img width="70%" src="https://github.com/user-attachments/assets/cdff5afd-300f-415d-a5c2-6362b9d6d3ae">

## Embedding
<img src="https://github.com/user-attachments/assets/a7ec52b5-838d-47c8-b98c-dcc628a0b6b6">

### 1. Token Embedding

#### One Hot Vector 
- 각 토큰이 벡터 형태로 표현되어 모델의 Input으로 들어갈 수는 있다.
- 각 벡터들 사이의 거리가 모두 동일하기 때문에 토큰 사이의 유사성을 나타낼 수 없다.

![image](https://github.com/user-attachments/assets/c41ae3d6-8725-413a-82d8-b0689b050f2f)

#### Embedd Vector
- 모든 토큰들을 One hot vector로 표현하게 되면 고차원에 적은 벡터가 있는 상태가 되고 모델의 수렴성이 낮아진다.
- 위와 같은 이유들로 토큰들의 차원을 축소를 거쳐 Embedd Vector가 된다. 이 과정이 Embedding이다. 

![image](https://github.com/user-attachments/assets/89549934-f2cf-4b04-8997-7c31f987f125)

#### 토큰 간의 유사성
![image](https://github.com/user-attachments/assets/1fde7e96-2d8b-4413-aeec-41f8a276789c)

## REF
https://ainote.tistory.com/17 <br/>
https://epozen-dt.github.io/GPT/ <br/>
https://www.ericjwang.com/2023/01/22/transformers.html <br/>
https://www.bluelabellabs.com/blog/how-to-fine-tune-a-causal-language-model-with-hugging-face/ <br/>
