ai advanced
- 텍스트 전처리 핵심
  - 의미 있는 단위로 분리 
    - 문장, 단어, 형태소
    - LLM에서 별도 tokenizer 사용

- N-gram
  - 연속된 n개의 단어 묶음 -> 문맥 반영
  - ```
     text = "딥러닝 모델을 학습시키기 위해 데이터를 전처리합니다."`
     words = text.split()`
     bigrams = [" ".join(words[i:i+2]) for i in range(words)-1)]`
     print(bigrams[:3]) ``
    ```
- 정규화
  - 텍스트를 표준 형태로 변환
    - 대소문자 통일
    - 숫자 -> NUM 치환
    - 반복 문자 축소
    - 불필요한 공백 제거
    ```
       text = "와와아아아 대박!!!! 2025년"
       text = re.sub(r'\d+', 'NUM', text)
       text = re.sub(r'(.)\1{2,}, r'\1\1', text)
     ```
- 불용어(stopword)처리
  - 의미없는 조사, 접속사 

- 실전 적용
  - 1) 정제 -> 2) 토큰화 -> 3) 불용어 제






