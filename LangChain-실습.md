## LangChain 실습
### 기본 체인
```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

# prompt + model + output parser
prompt = ChatPromptTemplate.from_template("You are an expert in astronomy. Answer the question. <Question>: {input}")
llm = ChatOpenAI(model="gpt-4o-mini")
output_parser = StrOutputParser()

# LCEL chaining
chain = prompt | llm | output_parser

# chain 호출
answer = chain.invoke({"input": "지구의 자전 주기는?"})
print(answer)
```
```
지구의 자전 주기는 약 24시간입니다. 이것은 하루 동안 지구가 자전하는 시간을 의미합니다. 지구는 자전하면서 자전축 주위를 돌며 하루가 지나가는 것처럼 보이게 됩니다.
```
### 멀티 체인
```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

prompt1 = ChatPromptTemplate.from_template("translates {korean_word} to English.")
prompt2 = ChatPromptTemplate.from_template(
    "explain {english_word} using oxford dictionary to me in Korean."
)

llm = ChatOpenAI(model="gpt-4o-mini")

chain1 = prompt1 | llm | StrOutputParser()

chain1_answer = chain1.invoke({"korean_word":"미래"})
print(chain1_answer + '\n')

chain2 = (
    {"english_word": chain1}
    | prompt2
    | llm
    | StrOutputParser()
)

chain2_answer = chain2.invoke({"korean_word":"미래"})
print(chain2_answer)
```
```
The Korean word "미래" translates to "future" in English.

"미래"라는 한국어 단어는 영어로 "future"로 번역됩니다. 옥스포드 사전에서 "future"는 다음과 같이 정의됩니다: 

1. (명사) 아직 오지 않은 시간, 특히 현재 시점 이후의 시간.
2. (형용사) 앞으로 올 사건이나 상황과 관련된.

즉, "미래"는 아직 경험하지 않은 시간이나 사건을 나타내는 단어입니다.
```

## RAG 실습
### 데이터 로드
```python
# Data Loader - 웹페이지 데이터 가져오기
from langchain_community.document_loaders import WebBaseLoader

# 위키피디아 정책과 지침
url = 'https://ko.wikipedia.org/wiki/%EC%9C%84%ED%82%A4%EB%B0%B1%EA%B3%BC:%EC%A0%95%EC%B1%85%EA%B3%BC_%EC%A7%80%EC%B9%A8'
loader = WebBaseLoader(url)

# 웹페이지 텍스트 -> Documents
docs = loader.load()
```
### 텍스트 분할
```
from langchain.text_splitter import RecursiveCharacterTextSplitter

text_splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
splits = text_splitter.split_documents(docs)
```
### 인덱싱
```python
# Indexing (Texts -> Embedding -> Store)
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings

vectorstore = Chroma.from_documents(documents=splits,
                                    embedding=OpenAIEmbeddings())
```
### 생성
```python
rom langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnablePassthrough
from langchain_core.output_parsers import StrOutputParser

# Prompt
template = '''Answer the question based only on the following context:
{context}

Question: {question}
'''

prompt = ChatPromptTemplate.from_template(template)

# LLM
model = ChatOpenAI(model='gpt-4o-mini', temperature=0)

# Rretriever
retriever = vectorstore.as_retriever()

# Combine Documents
def format_docs(docs):
    return '\n\n'.join(doc.page_content for doc in docs)

# RAG Chain 연결
rag_chain = (
    {'context': retriever | format_docs, 'question': RunnablePassthrough()}
    | prompt
    | model
    | StrOutputParser()
)

# Chain 실행
rag_chain.invoke("격하 과정에 대해서 설명해주세요.")
```
```
격하 과정은 특정 정책이나 지침이 더 이상 필요하지 않거나 개선이 필요한 경우에 해당 문서를 수정하거나 중단하는 과정을 말합니다. 이 과정은 토론을 통해 진행되며, 논의가 충분히 이루어진 후에 제3의 편집자가 토론을 종료하고 평가한 후 상태 변경 총의가 형성되었는지 판단합니다. 폐지된 정책이나 지침은 {{중단}} 틀을 붙여 더 이상 사용하지 않는 것임을 알립니다. 소수의 공동체 인원만 지지하는 수필, 정보문 및 기타 비공식 문서는 주된 작성자의 사용자 이름공간으로 이동될 수 있습니다.
```
