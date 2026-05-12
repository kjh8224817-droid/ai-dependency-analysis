# 📊 AI 의존도와 대학생 취업 불안감 분석 (AI Dependency & Career Anxiety Analysis)

![Project Header](https://img.shields.io/badge/Data%20Analysis-Project-blue)
![Python](https://img.shields.io/badge/Python-3.8%2B-green)
![Pandas](https://img.shields.io/badge/Pandas-Latest-orange)

> **"AI는 도구인가, 독인가?"**  
> 본 프로젝트는 15,000명의 대학생 데이터를 바탕으로 AI 의존도가 실제 취업 준비도와 심리에 미치는 영향을 다각도로 분석한 데이터 사이언스 포트폴리오입니다.

## 📌 프로젝트 개요
생성형 AI의 보편화에 따라 대학생들의 학습 효율은 높아졌으나, 동시에 "AI가 내 능력을 대체할 것"이라는 막연한 불안감도 커지고 있습니다. 본 분석은 실제 AI 활용 방식이 취업 준비에 미치는 실질적인 영향을 데이터로 입증하고, 건강한 AI 활용 가이드를 제안하는 것을 목적으로 합니다.

## 📂 데이터셋 정보
*   **출처**: Kaggle (Student AI/Career Dataset)
*   **규모**: 15,000행 × 30열
*   **주요 변수**:
    *   `AI_Dependency`: AI 도구에 대한 의존도 (1-10점)
    *   `Placement_Anxiety`: 취업 및 구직 관련 불안감 수준
    *   `Career_Readiness`: 커리어 준비도 자가 평가 점수
    *   `Daily_AI_Usage`: 일일 평균 AI 사용 시간

## 🛠 분석 프로세스
1.  **Data Cleaning**: 불필요한 ID 제거 및 결측치 처리
2.  **EDA**: 의존도와 불안감 사이의 상관관계 파악
3.  **Threshold Analysis**: AI 사용 시간과 준비도 사이의 임계점(역U자형 관계) 도출
4.  **Major Comparison**: CS/IT 전공자와 비전공자 간의 인식 격차 분석
5.  **Visualization**: Seaborn/Matplotlib을 활용한 인사이트 시각화

## 🔑 핵심 분석 결과

### 1. AI 의존도와 취업 불안감의 상관관계
![의존도-불안감 상관관계](./ai-dependency-career-anxiety-chart1.png)
*   **심리적 임계점**: AI 의존도가 8점 이상인 그룹은 저의존군 대비 취업 불안감이 **34% 더 높음**.

### 2. 전공별 AI 일자리 대체 공포
![전공별 공포 격차](./ai-dependency-career-anxiety-chart2.png)
*   **직군별 격차**: 기술 발전 체감이 빠른 **CS/IT 전공자**들의 일자리 대체 공포 점수가 4.1점으로 전 직군 중 가장 높음.

### 3. AI 사용 시간과 취업 준비도
![사용시간-준비도 상관관계](./ai-dependency-career-anxiety-chart3.png)
*   **골든 타임**: 일일 AI 활용 시간이 **2~3시간**일 때 취업 준비도가 최고점(8.2점)을 기록하며, 5시간 초과 시 급격히 하락함.

## 🚀 시작하기
### 환경 설정
```bash
pip install pandas matplotlib seaborn numpy
```

### 실행 방법
1.  `AI 의존도와 대학생 취업 불안감 분석.ipynb` 파일을 Jupyter Notebook 또는 Google Colab에서 엽니다.
2.  동일 경로에 `ai_dependency_career_anxiety_students.csv` 파일이 있는지 확인합니다.
3.  셀을 순서대로 실행하여 분석 결과와 시각화 차트를 확인합니다.

## 📄 라이선스
이 프로젝트는 교육 및 포트폴리오 목적으로 제작되었습니다. 데이터 출처인 Kaggle의 라이선스 정책을 따릅니다.

---
**👨‍💻 제작자**: [USER NAME]  
**🔗 블로그 요약본**: [블로그 주소 링크]
