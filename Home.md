# LLM 추론을 위한 프롬프트 기법

프롬프트 엔지니어링은 대형 언어 모델(LLM, Large Language Model)을 효율적으로 활용하기 위해 적절한 입력 형식을 설계하는 과정입니다. 아래는 LLM 추론을 위해 널리 사용되는 주요 프롬프트 기법들에 대한 설명입니다.

## 기법 간 비교

| 기법               | 예제 포함 | 추론 방식                     | 주요 활용 사례             |
|--------------------|-----------|-------------------------------|----------------------------|
| In-Context         | 가능      | 컨텍스트 기반 학습            | 다양한 학습 상황           |
| Zero-Shot          | 없음      | 명령 기반                     | 간단한 작업                |
| Few-Shot           | 1~5개     | 예제 기반                     | 번역, 요약 등              |
| CoT                | 없음      | 단계별 추론                   | 수학, 논리 문제            |
| SC                 | 없음      | 단순 단계                     | 간단한 프로세스            |
| ToT                | 없음      | 다중 경로 탐색                | 복잡한 문제                |
| ReAct              | 없음      | 추론 + 행동                   | 대화형 시스템              |
| RAG                | 없음      | 검색 + 생성                   | 정보 검색, QA 시스템       |

---

## 1. 인-컨텍스트 학습 (In-Context Learning)

### 개념  
LLM이 새로운 작업을 수행하기 위해 추가적인 모델 학습 없이, 입력 프롬프트에 제공된 예제를 바탕으로 작업을 수행하는 방식입니다.  
모델은 제공된 예제를 "컨텍스트"로 간주하고 이를 기반으로 추론합니다.

### 특징
- **Few-Shot, One-Shot, Zero-Shot**의 기반 기법
- 학습된 지식을 활용하여 문제 해결

---

## 2. 제로-샷 학습 (Zero-Shot Learning)

### 개념  
모델이 **예제 없이** 주어진 문제를 해결하도록 하는 기법입니다.  
사용자는 단순히 **명확한 지시(prompt)** 만 제공하면 됩니다.

### 예시
```
Prompt: "Summarize the following paragraph in one sentence: [텍스트]"
```

### 장점
- 예제 준비 불필요
- 간단한 작업에 적합

---

## 3. 퓨-샷 학습 (Few-Shot Learning)

### 개념  
프롬프트에 **몇 개의 예제**를 포함하여 모델이 작업의 형식과 의도를 더 잘 이해하도록 유도하는 기법입니다.  
예제의 수는 일반적으로 1~5개 내외로 설정합니다.

### 예시
```
Prompt: "Translate the following sentences from English to Spanish:
1. I love coffee. -> Me encanta el café.
2. How are you? -> ¿Cómo estás?
3. Where is the library? ->"
```

### 장점
- 모델의 응답 품질 향상
- 학습 데이터가 많지 않은 경우 유용

---

## 4. 체인 오브 소트 (Chain-of-Thought, CoT)

### 개념  
모델이 문제를 단계별로 해결할 수 있도록, **중간 추론 과정**을 명시적으로 유도하는 기법입니다.  
이 접근법은 논리적 사고를 필요로 하는 복잡한 문제에 적합합니다.

### 예시
```
Prompt: "Solve the following math problem step by step:
Question: A train travels 60 miles per hour. How far does it travel in 3 hours?
Answer: Step 1: The train's speed is 60 miles per hour. 
Step 2: Multiply the speed by the time to find the distance.
Step 3: 60 * 3 = 180.
Final Answer: 180 miles."
```

### 장점
- 복잡한 문제 해결 능력 향상
- 논리적 사고 유도

---

## 5. 단순 체인(Simple Chain, SC)

### 개념  
작업을 간단한 단계로 나누어 순차적으로 수행하는 방식입니다.  
각 단계의 출력은 다음 단계의 입력으로 사용됩니다.

### 특징
- CoT와 유사하지만, 단계가 간결하고 명시적
- 단순한 작업 처리에 적합

---

## 6. 트리 오브 소트 (Tree-of-Thought, ToT)

### 개념  
복잡한 문제를 여러 **가능성의 가지(branch)** 로 나누고, 각 가지에서 추론을 진행하여 최적의 답을 선택하는 기법입니다.

### 특징
- CoT보다 다양한 추론 경로를 탐색
- 문제 해결을 위한 최적화된 접근법 제공

---

## 7. ReAct (Reasoning + Acting)

### 개념  
추론(Reasoning)과 행동(Acting)을 결합하여, 모델이 주어진 작업을 수행하면서 동시에 중간 과정을 설명하거나, 액션을 취할 수 있도록 유도하는 기법입니다.

### 특징
- 모델의 결정 과정을 투명하게 표현
- 인터랙티브 시스템에서 활용 가능

---

## 8. RAG (Retrieval-Augmented Generation)

### 개념  
외부 지식 기반(데이터베이스, 검색 엔진 등)에서 관련 정보를 검색(Retrieval)한 후, 이를 LLM의 입력에 포함시켜 응답을 생성(Generation)하는 기법입니다.  
모델의 고립된 언어 능력을 보완하여 최신 정보에 접근할 수 있습니다.

### 특징
- 최신 정보 제공
- 데이터 기반의 정확한 응답 생성

---


## 결론

프롬프트 기법은 작업의 복잡도와 목표에 따라 선택적으로 적용해야 합니다. 적절한 기법을 활용하면 모델의 성능과 효율성을 크게 향상시킬 수 있습니다.
```