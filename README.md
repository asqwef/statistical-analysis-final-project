# 특정 학교의 특정 학과 입학 전형 추천 모델 
1. 프로젝트 소개
상명대 컴퓨터과학과 합격자 데이터를 기반으로 한 수시 적합도 분석 툴

2. 주요 로직
정량 평가: 성적, 출결, 생기부 페이지 수 합산

정성 평가: S-BERT 모델 활용, 합격자 세특과의 문맥 유사도 측정

데이터 정규화: 20.7점 만점 지표를 100점 만점으로 변환하여 지표 간 체급 통일

score_quant = (susi_compatibility / 20.7) * 100

3. 판정 알고리즘
** 평균 점수(final_avg) **와 ** 지표 간 차이(score_diff) **를 동시 고려

특정 지표 과락(35점 미만) 및 불균형(40점 이상 차이) 판정 로직 포함

4. 사용 기술
Language: Python

Library: Pandas, Numpy, Sentence-Transformers

Model: S-BERT (Sentence-BERT)

5. 파일 구조
LastTeamPlay.ipynb: 데이터 전처리 및 판정 메인 코드

data/: 분석에 사용된 CSV 데이터셋
