---
Date: 2026-09-18
topic:
in progress: false
done: true
summary: 알고리즘 명확하게 & 1차 실험
---
## Milestones

==오탐(FP)보다 미탐(FN)을 줄이는 게 더 중요==

### Tool 비교

- 2024-09-19. 8879 packages -> 100 sampling(8 vulnerable-labeled)
- *CHARON*
	- 입력: 100
	- 분석: 85
		- fail: CHARON의 사전 filter; C/C++ add-on, JS 코드가 없거나, 사전 정의된 sink가 없어서 분석 대상이 아니라고 판단
	- 취약 가능성 보고: 2
		- `giantpune-multi-hashing`
			- integer overflow 4건
			- PoC: plus 연산이 memcpy 근처에 있다는 것만 보고 ==FP== (bound 증명 없이 패턴만 매칭)
		- `jspmserialport`
			- strcpy overflow
			- MEMORY_CORRUPTION_ALLOCATION_COPY
			- PoC: heap oveflow ==TN==
	- -> 위험해 보이는 함수 호출 자체만 보고, 앞뒤 맥락(e.g., buffer 크기 확인 등)은 확인하지 않음.
	- ==Result==
		- TP(vuln_labeled -> vulnerable): 1
		- FN(vuln_labeled -> benign): 7 (bigint-buffer/hummus/muhammara/prebuild-lwip/speaker 도구 자체 한계로 분석 시도도 불가)
		- FP(negative -> vulnerable): 24
		- TN(negative -> benign): 68

- *XBind*
	- 입력: 100
	- 분석: 94 (timeout fail 6)
	- ![[Pasted image 20260917163232.png|645]]
	- ==Result==
		- TP(vuln_labeled -> vulnerable): 4
		- FN(vuln_labeled -> benign): 4
		- FP(negative -> vulnerable): 1
		- TN(negative -> benign): 85
		- `jspmserialport`
			- strcpy overflow 취약점 정확하게 탐지
	- Native sink 탐지(12개): CPG 특정 연산자/함수 이름 패턴 매칭(각 취약점별로 CWE 예시나 설명에 등장하는 함수로 정의) & `.reachableByFlows`
		- 12개 카테고리 각각 전용 함수, 실제 CWE 데모 예시랑 대조 검증까지 근거 명확
	- Native sanitizer 탐지
		- `dominance` + 카테고리별 raw count 채택 규칙 코드 반영
		- 작동: Joern `.dominates` API로 조건문이 CFG 상 sink를 거치는지 판단
		- 어떤 조건문은 유효하다고 인정할 것인지: 7개 CWE 실제 NVD 패치 커밋 2,787건에서 신규 추가된 조건문을 정규식으로 추출해서 구문 형태(동등비교 조기리턴/negation/범위비교/단일함수호출/복합/무비교)로 분류하고 카테고리 자체에서 10번 이상 등장하는 형태만 채택
	- JS sanitizer 탐지
		- JS에서 native로 값이 넘어가기 전에 걸리는 검증. 근데 JS 체크가 타입/범위는 검증할 수 있지만 메모리 생명주기(소유권/UAF)는 검증할 수 없음.

- *Bilingual Problems-Style*
	- 입력: 100
	- 분석: 93
	- 방법론 정의
		- Implementation: XBind $-$ argument-level matching $-$ 전체 JS input to native 경로 탐색
		- JS boundary caller-native callback 연결
		- 경계 2개 함수의 intra-procedural 그래프만 분석(maxDepth=1)
		- 경로상 sanitizer가 하나라도 있으면 안전으로 판단(path-insensitive 판정) <- sanitizer dominance, argument 연관성 X
		- 실제 결과에서도 경계 함수에 sink만 있으면 취약 판정(FP↑)
	- ==Result==
		- TP(vuln_labeled -> vulnerable): 23
		- FN(vuln_labeled -> benign): 3
		- FP(negative -> vulnerable): 40
		- TN(negative -> benign): 27

- *LLMs*
	- ==sink 정보 제공/제공X==
---

### Research Questions
- RQ1: 최신 버전 툴 적용(JS, native 모든 결과 1장~) + case(appendix로 빼도)
- RQ2: 기존 기술 비교 (4개끼리 비교) - 패키지 100개 or flow 단위(수동검증 가능한 만큼)
- LLMs 비교할 때: C sink 함수 (file, line) 제공
- RQ3: Ablation
- RQ4: performance
---


## Action items

- GT 데이터셋 크기 ↑
- npm native extension을 최신 버전으로 다시 내려받고 현재 알고리즘으로 실험 후 취약 패키지 report -> ==1000개==
- LLM으로 탐지 성능 실험
---


## Comments

- 최소한 기준: vuln 50 vs. safe 50 (P/R 0.8)
- GHSA <-> CVE/CWE 수집 방법론 정리
- 다음주: 실험 데이터셋 증가 & 알고리즘 정리
---