
실행 방법

모든 스크립트는 프로젝트 루트 디렉토리에서 실행

1. 가상 데이터(Reads) 생성
```bash
python scripts/generate_data.py
```
사전에 준비된 Reference Genome(FASTA)에서 100bp 길이의 가상 리드를 시뮬레이션하여 생성

### 2. 매핑 파이프라인 단일 실행 (Project 모델)
```bash
python Project/src/main.py
```
`Outputs/` 폴더에 매핑 결과(SAM)를 저장
Benchmark 모델을 실행하려면 `python Benchmark/src/main.py`를 실행

### 3. 성능 비교 벤치마크 실행 (마이크로 스케일)
```bash
python scripts/run_micro_benchmark.py
```
Benchmark 모델과 최적화된 Project 모델을 순차적으로 실행 및 결과 출력

### 4. 결과 분석 및 시각화
```bash
python scripts/plot_mismatch.py
```
매핑 결과를 분석해 알고리즘의 정확도 및 Mismatch 에러 양상을 그래프 형식으로 시각화
