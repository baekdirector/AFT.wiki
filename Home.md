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
  - 1) 정제 -> 2) 토큰화 -> 3) 정규화 -> 4) 불용어 제

```
# 정규표현식 기본 패턴
text = "연락처: 010-1234-5678, 이메일: user@example.com, 날짜: 2024-01-15"

# 전화번호 찾기
phone_pattern = r'\d{3}-\d{4}-\d{4}'
phones = re.findall(phone_pattern, text)
print(f"전화번호: {phones}")

# 이메일 찾기
email_pattern = r'[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}'
emails = re.findall(email_pattern, text)
print(f"이메일: {emails}")

# 날짜 찾기
date_pattern = r'\d{4}-\d{2}-\d{2}'
dates = re.findall(date_pattern, text)
print(f"날짜: {dates}")
```




