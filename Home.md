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

patterns = {
    '숫자': r'\d+',
    '영문 단어': r'[a-zA-Z]+',
    '한글 단어': r'[가-힣]+',
    '괄호 안 내용': r'\([^)]*\)',
    '문장 부호': r'[!?.,;:]',
    '버전 번호': r'\d+\.\d+'
}


```


```
"""텍스트 정제 함수"""
    # HTML 태그 제거
    text = re.sub(r'<[^>]+>', '', text)
    
    # URL 제거
    text = re.sub(r'http[s]?://\S+', '', text)
    
    # 이메일 제거
    text = re.sub(r'[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}', '', text)
    
    # 특수문자를 공백으로 치환 (한글, 영문, 숫자, 기본 문장부호만 유지)
    text = re.sub(r'[^가-힣a-zA-Z0-9\s.,!?]', ' ', text)
    
    # 연속된 공백을 하나로
    text = re.sub(r'\s+', ' ', text)
    
    # 앞뒤 공백 제거
    text = text.strip()

    # 이모지 제거
    emoji_pattern = re.compile("["
        u"\U0001F600-\U0001F64F"  # emoticons
        u"\U0001F300-\U0001F5FF"  # symbols & pictographs
        u"\U0001F680-\U0001F6FF"  # transport & map symbols
        u"\U0001F1E0-\U0001F1FF"  # flags
        "]+", flags=re.UNICODE)
    text = emoji_pattern.sub('', text)

    # 해시태그 처리 (태그만 추출)
    hashtags = re.findall(r'#\w+', text)
    text = re.sub(r'#\w+', '', text)
    
    # 멘션 제거
    text = re.sub(r'@\w+', '', text)
```

```
# morphemes : 의미를 가진 가장 작은 단위 (형태소)

"""한국어 토큰화 (간단한 공백 기반)"""
    # 문장 분리
    sentences = re.split(r'[.!?]+', text)
    sentences = [s.strip() for s in sentences if s.strip()]
    
    # 단어 분리
    words = text.split()
    
    # 형태소 단위 (간단한 조사 분리)
    morphemes = []
    josa_pattern = r'(은|는|이|가|을|를|에|에서|로|으로|와|과|의|도|만|부터|까지)$'
    
    for word in words:
        match = re.search(josa_pattern, word)
        if match:
            stem = word[:match.start()]
            josa = match.group()
            if stem:
                morphemes.append(stem)
            morphemes.append(josa)
        else:
            morphemes.append(word)
    
    return {
        'sentences': sentences,
        'words': words,
        'morphemes': morphemes
    }
```
```
# Unigram -> 1개의 토큰
# Bigram -> 2개의 토큰
# Trigram -> 3개의 토큰

# N-gram 토큰화
def get_ngrams(text, n=2):
    """N-gram 토큰 생성"""
    words = text.split()
    ngrams = []
    
    for i in range(len(words) - n + 1):
        ngram = ' '.join(words[i:i+n])
        ngrams.append(ngram)
    
    return ngrams

text = "딥러닝 모델을 학습시키기 위해 데이터를 전처리합니다"

print("=== N-gram 토큰화 ===")
for n in [1, 2, 3]:
    ngrams = get_ngrams(text, n)
    print(f"{n}-gram: {ngrams}")
```

```
def normalize_text(text):
    """텍스트 정규화"""
    # 대소문자 통일 (영문)
    text = text.lower()
    
    # 숫자 정규화
    text = re.sub(r'\d+', 'NUM', text)
    
    # 반복 문자 축소
    text = re.sub(r'(.)\1{2,}', r'\1\1', text)
    
    # 공백 정규화
    text = re.sub(r'\s+', ' ', text)
    
    return text.strip()

# 테스트
texts = [
    "Python3와 Python2는 다릅니다!!!!!!",
    "와아아아아아 대박!!!!   너무    좋아요",
    "가격은 15,000원 입니다. 2024년 1월 출시"
]

print("=== 정규화 결과 ===")
for text in texts:
    normalized = normalize_text(text)
    print(f"원본: {text}")
    print(f"정규화: {normalized}\n")

```
```
# 한글 자모 분리/결합 (간단한 예시)
def normalize_korean_chars(text):
    """한글 문자 정규화"""
    # ㅋㅋㅋ, ㅎㅎㅎ 같은 자음 반복 정규화
    text = re.sub(r'[ㅋ]{2,}', 'ㅋㅋ', text)
    text = re.sub(r'[ㅎ]{2,}', 'ㅎㅎ', text)
    text = re.sub(r'[ㅠㅜ]{2,}', 'ㅠㅠ', text)
    
    # 이상한 띄어쓰기 교정 (간단한 규칙)
    text = re.sub(r'\s+([.,!?])', r'\1', text)  # 문장부호 앞 공백 제거
    
    return text
```
### 핵심 전처리 기법

| 기법 | 목적 | 주요 방법 |
|------|------|----------|
| 정규표현식 | 패턴 매칭 | `re.findall()`, `re.sub()` |
| 텍스트 정제 | 노이즈 제거 | HTML, URL, 특수문자 제거 |
| 토큰화 | 단위 분할 | 문장, 단어, 형태소 분리 |
| 정규화 | 표준화 | 대소문자, 숫자, 반복 처리 |
| 불용어 제거 | 중요 단어 추출 | 빈도 높은 무의미 단어 제거 |

### 정규표현식 주요 패턴

| 패턴 | 설명 | 예시 |
|------|------|------|
| `\d+` | 숫자 | 123, 456 |
| `[가-힣]+` | 한글 단어 | 안녕, 세계 |
| `[a-zA-Z]+` | 영문 단어 | Hello, World |
| `\s+` | 공백 | 공백, 탭, 줄바꿈 |
| `.+?` | 최소 매칭 | 욕심없는 매칭 |

### 실습 완료 체크리스트

✓ 정규표현식으로 패턴 추출  
✓ 텍스트 정제 및 노이즈 제거  
✓ 토큰화와 N-gram 생성  
✓ 텍스트 정규화 적용  
✓ 불용어 처리 및 키워드 추출  
✓ 뉴스 전처리 파이프라인 구축



***

## BOW (Bag of Words)




## BOW (Bag of Words)








