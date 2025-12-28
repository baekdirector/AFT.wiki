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
### 텍스트 데이터 변환의 주요 기법

문서분류, 키워드추출, 검색, 유사도계산에 많이 사용

## BOW (Bag of Words)
- 텍스트를 묶음으로 처리
- 단어의 출현 횟수를 벡터로 표현하는 알고리
  - 문서 -> 단어 분리(tokenization) -> 단어 가방 -> 단어 빈도(counter) -> 벡터표현 
  - 대부분 단어가방에 포함되지 못한 단어는 카운트 0 -> sparse한 벡터, 메모리 낭비, 계산 비효
  - 단점은 순서 무시하기 때문에 복잡한 맥락에서 내용이해가 어려움
  - 장점은 구조가 단순해 계산이 빠름


## TF-IDF (Term Frequency - Inverse Decument Frequency)
- TF : 문서 내 단어 비율을 통해 텍스트 indexing
- IDF : 각 단어의 중요도에 대한 로그값, 전체문서수 / 해당 단어가 포함된 문서 
  - tfidf(t,d,D) = tf(t,d) x idf(t,D)

## 문서유사도
- 임베딩 방식과 유사
- Cosine similarity
  - 두 문서 벡터가 얼마나 비슷한 방향인지?
- Euclidean Distance
  - 두 벡터의 직선 거리
## N-gram

## 텍스트 데이터 분포 시각화
- 단어 빈도 분포
  - 상위 n개 단어 막대그래프
- 문서 길이 분포
  - 히스토그램 / 박스플롯
- 문서 유사도 히트맵
  - TF-IDF 기반 cosine 유사



***

### 핵심 텍스트 변환 기법

| 기법 | 설명 | 사용 시기 |
|------|------|----------|
| BOW | 단어 출현 횟수 벡터 | 간단한 분류, 기초 분석 |
| TF-IDF | 단어 중요도 반영 벡터 | 문서 검색, 키워드 추출 |
| N-gram | 연속 단어 패턴 | 구문 분석, 언어 모델 |
| Co-occurrence | 단어 동시 출현 | 단어 관계 분석 |

### 주요 통계 지표

| 지표 | 의미 | 계산 방법 |
|------|------|----------|
| 어휘 다양성 | 텍스트 풍부도 | 고유단어수/총단어수 |
| Zipf's Law | 단어 분포 법칙 | 순위-빈도 로그 관계 |
| 코사인 유사도 | 문서 유사성 | 벡터 내적/노름곱 |
| TF | 단어 빈도 | 단어수/문서길이 |
| IDF | 역문서 빈도 | log(총문서수/포함문서수) |

### 실습 완료 체크리스트

✓ Bag of Words (BOW) 구현  
✓ TF-IDF 계산 및 적용  
✓ 텍스트 통계 분석  
✓ 단어 빈도 시각화  
✓ N-gram 분석  
✓ 문서 유사도 계산  
✓ 텍스트 특징 추출

***
- pickle : python 객체를 직렬화해 파일로 저장, 불러오기 기
- staticmethod : 클래스 상태와 무관하게 독립 실행되는 메서

***
### 구현한 주요 기능

| 모듈 | 기능 | 주요 메서드 |
|------|------|------------|
| TextPreprocessor | 텍스트 전처리 | clean_text(), tokenize(), normalize() |
| FeatureExtractor | 특징 추출 | extract_bow(), extract_tfidf(), extract_statistics() |
| TextAnalyzer | 통합 분석 | train(), analyze(), save_model() |
| FileProcessor | 파일 입출력 | read_text_file(), process_directory() |
| ReportGenerator | 리포트 생성 | generate_text_report(), generate_visualization() |

### 분석 기능

| 기능 | 설명 |
|------|------|
| 전처리 | HTML/URL 제거, 정규화, 토큰화, 불용어 제거 |
| 통계 분석 | 단어 수, 문장 수, 평균 길이 등 |
| 감정 분석 | 긍정/부정/중립 분류 |
| 카테고리 분류 | AI/ML, 개발, 데이터, 비즈니스 |
| 키워드 추출 | 빈도 기반 상위 키워드 |
| N-gram 분석 | 연속 단어 패턴 추출 |

### 실습 완료 체크리스트

✓ 텍스트 전처리 파이프라인 구축  
✓ 특징 추출 모듈 구현  
✓ 통합 분석 엔진 개발  
✓ 파일 기반 배치 처리  
✓ 분석 리포트 자동 생성  
✓ 결과 시각화  
✓ 모델 저장 및 로드

***




