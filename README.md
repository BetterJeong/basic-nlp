# 딥 러닝을 이용한 자연어 처리 입문 실습

위키독스 책 『딥 러닝을 이용한 자연어 처리 입문』을 공부하며 따라 해 본 실습 코드입니다. 판다스 프로파일링과 텍스트 전처리(토큰화, 표제어·어간 추출, 불용어, 정규 표현식, 정수 인코딩, 패딩)를 다룹니다.

- 기간: 2023.08 ~ 2023.09
- 기술: Python, pandas, pandas-profiling, NLTK, KoNLPy, TensorFlow(Keras), NumPy

## 구성

| 경로 | 내용 |
| --- | --- |
| `chapter01/pandas_profiling.py` | 스팸 메일 데이터로 판다스 프로파일링 리포트 만들기 |
| `chapter01/spam.csv` | 실습용 스팸 메일 데이터 |
| `chapter02/english_korean_tokenize_with_NLTK_KoNLPy.py` | NLTK 영어 단어 토큰화·품사 태깅, KoNLPy Okt 한국어 형태소 분석 |
| `chapter02/lemmatization_with_NLTK_and_WordNetLemmatizer.py` | WordNetLemmatizer로 표제어 추출 |
| `chapter02/stemming_with_porter.py` | 포터 스테머로 어간 추출 |
| `chapter02/stemming_with_lancaster.py` | 포터·랭커스터 스테머 결과 비교 |
| `chapter02/stopword_with_NLTK.py` | NLTK 영어 불용어, Okt로 한국어 불용어 제거 |
| `chapter02/regular_expression_with_re.py` | `re` 모듈 정규 표현식 문법과 텍스트 전처리 |
| `chapter02/regular_expression_with_RegexpTokenizer.py` | RegexpTokenizer로 단어 토큰화 |
| `chapter02/integer_encoding.py` | 딕셔너리, Counter, FreqDist, Keras Tokenizer로 정수 인코딩 |
| `chapter02/padding_with_numpy.py` | NumPy로 패딩 |
| `chapter02/padding_with_keras.py` | Keras `pad_sequences`로 패딩 |

## 실행 방법

주피터 노트북에서 `.py`로 내보낸 파일이라 `# In[ ]:` 셀 표시가 남아 있습니다. 노트북에서 셀 단위로 실행하는 것이 맞습니다.

- 스크립트로 그대로 실행하면 값만 적은 줄(`padded`, `r.search(...)` 등)은 아무것도 출력하지 않습니다.
- `english_korean_tokenize_with_NLTK_KoNLPy.py`의 `pip install konlpy` 줄은 셀에서 쓰던 명령이라 스크립트로는 문법 오류가 납니다.
- `chapter01/pandas_profiling.py`는 데이터 경로가 `C:\git\basic-nlp\chapter01\spam.csv`로 고정되어 있어 자기 경로로 바꿔야 합니다.
- 코드에서 쓰는 패키지: pandas, pandas_profiling, nltk, konlpy, tensorflow, numpy. pandas-profiling은 이후 ydata-profiling으로 이름이 바뀌었습니다.

## 참고

- [딥 러닝을 이용한 자연어 처리 입문 (위키독스)](https://wikidocs.net/book/2155)
