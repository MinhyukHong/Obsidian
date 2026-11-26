---
Date: 2026-09-30
topic:
in progress: true
done: true
summary:
---
## Milestones

### Ablation

- Asynchronous execution on/off
	- 비동기 실행 경로 모델 제거
- Argument-level matching on/off
	- ==인자 단위 정밀 매칭 제거==
	- JS 측: 어떤 인자라도 user input으로 받고 callback(호출)에서 파라미터 흐름이 있으면 통과
	- Native 측: 콜백 안에서 info[], args[] 등을 구분하지 않음 (various paths)
	- 함수 단위로만 국한하지 않은 이유: FP가 폭발적으로 증가하기도 하고, 기존 tool들과 차별성 때문에
	- ==함수단위로==
- Both
	- 비동기/인자 단위 모두 제거

- RQ 1 ⇔ RQ 2
	- RQ 1: Effectiveness >> Real world(강조할 점-patch) >> 수집-발견(탐지)-보고patch- 1~2개 Appendix
	- RQ 2: Detection Accuracy
---

#### Result

- XBind(full)
	- 패키지 단위: TP=41 FN=9 FP=10 TN=40
	- Precision=0.80  Recall=0.82
	- 파일 단위: file hit=39 / 탐지=41  (95%)

- XBind-async(No asynchronous execution)
	- 패키지 단위: TP=29 FN=21 FP=14 TN=36
	- Precision=0.67  Recall=0.58
	- 파일 단위: file hit=22 / 탐지=29  (76%)

- XBind-arg(No argument matching)
	- 패키지 단위: TP=26 FN=24 FP=17 TN=33
	- Precision=0.60  Recall=0.52
	- 파일 단위: file hit=19 / 탐지=26  (73%)

- No both
	- 패키지 단위: TP=24 FN=26 FP=14 TN=36
	- Precision=0.63  Recall=0.48
	- 파일 단위: file hit=19 / 탐지=24  (79%)
---

### Real world 적용

- 1,292 고유 패키지 수집(npm registry) -> 1,206 (분석 가능 `native_src`)
- CPG 빌드 / 분석
---


## Action items

- GT 200개 ↑
- 100개 - 진짜 정답을 찾기 위해 보수적으로 잡음.
- 특정 API만 -> 휴리스틱
---


## Comments

- 바인딩 레이어 분포
- + 추가로 통계 재밌어할만한 거 찾아보기
- + 바인딩 레이어 여러개

### Patch commit
https://github.com/EdAlegrid/array-gpio/pull/11
https://github.com/OSGeo/gdal/pull/14921/changes/25fe8f5c98e6db0b178daa94cf59d8c3818f3783
https://github.com/meza/curseforge-fingerprint/pull/237

Total: 9개

---