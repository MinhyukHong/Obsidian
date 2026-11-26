---
Date: 2026-11-23
topic:
in progress: true
done: true
summary:
---
## 주제 선정

### JavaScript npm 악성 패키지 탐지

- DONAPI (USENIX '24)
	- ![Figure 1](1123meeting_1.png)
	- 정적 + 동적 결합 → 악성 패키지 탐지
	- ==Methodology.==
		- npm 340만 패키지, 삭제된 악성 패키지의 .tgz도 보존
		- 6 modules:
			- Code dependencies reconstructor: 진입점(scripts, main, exports, imports, bin)과 의존 파일을 AST로 병합해서 하나의 `.js`로 만듦(깊이 2)
			- Malicious shell command detector: package.json 스크립트, 도커 샌드박스, child_process 인자를 YARA 규칙으로 판정
			- Obf code detector: 25개 난독화를 특징으로 RF 분류, 난독화면 동적으로, 아니면 정적으로 보냄
		- ==Evaluation.==
			- Malicious 1,159 & Benign 3,000개에서 F1 95.12%
			- 저자가 인정하는 한계: bash/sh 파서만 있어서 Windows 셸 미지원, 타임아웃으로 sleep 기반의 회피 미탐, 환경변수나 외부 조건에 의존하는 패키지는 FN(커버리지 저하)

- How Effective Are NPM Malicious Package Detectors? (ASE '26)
	- 기존 도구 11개를 한 벤치마크 위에서 실험하는 empirical study.
	- ==Methodology.==
		- Malicious 6,420 & Benign 7,288. 악성은 학술 데이터셋 및 보안 권고(삭제된 패키지도 포함), 정상은 다운로드 상위에서 내려 받음
		- 두 도구(GuardDong, OSSGadget)로 악성 코드 위치를 찾은 다음, GPT로 주변 코드를 확장, Sentence-BERT로 군집화해서 연구자들이 행위 범주, evasion technique을 라벨링
		- 핵심 차별점: 11개 전부 소스 코드를 읽어서 FP, FN 이유를 도구 설계 level에서 분석
		- RQ: 성능의 구조적 원인, 공격/탐지 상호작용, performance 문제, 조합 원리
	- ==Evaluation.==
		- 악성코드 위치를 GuardDog으로 탐지해놓고 GuardDog으로 평가도 진행함. 유리하게 측정되었을 가능성.
		- 저자가 인정하는 한계: 정상셋이 인기 패키지에 치우침
		- Dynamic code execution, web injection, credential theft는 구조적으로 미탐
---

### Cross-Language

- NodeMedic-Fine (NDSS '25)
	- ![Figure 3](1123meeting_3.png)
	- Node.js 패키지의 ACI, ACE 취약점을 동적 taint 분석으로 찾고 PoC 익스플로잇을 자동 합성해서 exploitable 한지 확인
	- ==Methodology.==
		- 패키지 API 입력은 타입, 구조가 다양하기 때문에 고정된 상수 하나로만 호출하면 놓침(기존 도구 NodeMedic 한계)
		- 올바른 타입, 구조, 문법적으로 유효한 JS 페이로드가 필요
		- 타입/구조 인식 퍼저: 커버리지 기반으로 다양한 타입의 입력을 생성하고, `getField` 피드백으로 객체 필드를 재구성
		- 타입/구조 추론: provenance graph를 잎에서 sink로 거슬러 올라가면서 타입 격자(type lattice)로 입력의 타입과 구조를 추론해 합성에 넘김
		- 세밀한 제약: slice, replace 같은 문자열 연산의 SMT 모델과 암묵적 형변환 처리, 페이로드 변형 추가
		- Enumerator: ACE용으로 문법적으로 유효한 JavaScript 완성문을 생성
	- ==Evaluation.==
		- potential flow 중 30% 정도만 자동으로 확인됨. 나머지는 익스플로잇을 못 만들었을 뿐 취약할 수 있어서 미탐 flow의 처리가 중요.
		- ACI에서는 ==🔴TP 64, FP 40==으로 오탐이 많음.
		- 패키지 당 첫 flow에서 멈춤. 즉 첫번째 오탐이면 나머지 진짜 취약점을 놓칠 가능성이 다분. (저자도 인정한 한계)
		- 다중 입력 미지원

- INSIGHT (ASE '22)
	- ![Figure 4](1123meeting_4.png)
	- Python/Java 프로젝트가 FFI로 호출하는 C 라이브러리가 '취약 버전'인지 찾아내는 자동화 도구
	- ==Methodology.==
		- C 라이브러리 추출 (`.so`)
		- C 프로젝트 버전 추적: Ubuntu, Debian, Arch의 모든 C 라이브러리 메타데이터를 담은 DB를 만들고 어느 프로젝트 버전에서 나왔는지 식별
		- 취약 C-API분석: 취약 버전으로 판별되면, CFFI/Cython/Ctypes(Python-C)와 JNI/JNA(JAVA-C)의 FFI 호출 패턴을 파싱해서 ==🟢클라이언트 코드가 실제로 그 취약 API에 접근하는지 확인==
	- ==Evaluation.==
		- CVE 탐지 정밀도: 32.9% (유사도 기반 버전 식별의 한계)
		- 버전 추적 자체가 전체 패키지의 75% (나머지는 판정 불가)
		- 취약 API 위치 파악도 제한적

- PyXsieve (?)
	- ![Figure 5](1123meeting_5.png)
	- INSIGHT (ASE '22)와 비슷한데, 버전을 유사도 추정이 아닌 provenance 복원으로 정밀도를 끌어올림. Python 패키지 번들 네이티브 라이브러리 대상.
	- ==Methodology.==
		- `.so`의 정확한 OS 패키지, 버전, 업스트림 릴리즈 탐지.
		- OS 패키지 매칭: Python 패키징 도구(auditwheel)가 .so를 옮기면서 ELF 메타데이터만 바꾸고 .text와 .rodata는 바이트 그대로 둔다는 관찰을 사용. 보존된 영역을 SHA-256으로 해싱해, 역대 OS 패키지 바이너리 DB와 정확히 대조.
		- 업스트림 버전 복원: 라이브러리별 버전 복원 규칙을 적용. 라이브러리가 노출하는 버전 API를 호출해 읽는 동적 규칙을 LLM(Claude Opus 4.7)으로 생성.
		- 그 위에 Cross-language 호출 그래프를 만듦(Python 호출 그래프와 바이너리 호출 그래프를 의존성 경계에서 이어 붙임)
		- 취약 함수가 Python 코드에서 도달 가능한지 분석
	- ==Evaluation.==
		- 10만 PyPI 패키지 중 네이티브 라이브러리가 번들된 1,878개 대상.
		- CVE 탐지 precision 100%, recall 99.5%.
			- 비교: 유사도·문자열 기반 네 도구(INSIGHT 32.9%, BinaryAI 30.8%, cve-bin-tool 30.9%, LibvDiff 26.3%
		- 라이브러리 출처를 정확히 복원 + Reachability
---

### Package hallucination

- We Have a Package for You! (USENIX '25)
	- ![Figure 6](1123meeting_6.png)
	- LLM이 코드를 생성할 때 존재하지 않는 패키지 이름을 지어내는 현상(slopsquatting) 측정 → 공급망 공격
	- ==Methodology.==
		- Threat model: 공격자가 LLM이 반복해서 지어내는 가짜 패키지 이름을 수집하고, 그 이름으로 악성 패키지 레지스트리에 미리 등록. 사용자가 LLM 추천을 믿고 그 이름을 설치하면 감염.
		- 프롬프트 데이터셋: Stack Overflow 인기 질문 기반(언어당 9,600개), 인기 패키지 설명을 Llama-2로 프롬프트화
		- 코드 생성: 상용 오픈소스 16개 모델(GPT, CodeLlama, DeepSeak, etc.)로 Python, JavaScript 코드 576,000개 생성.
	- ==Evaluation.==
		- 탐지가 아니라 측정. 설치 전에 AI 추천 의존성을 검증하는 방어는 다루지 않음(저자도 향후 과제로 남긴 부분)
		- 빠르게 바뀌는 모델. 2026년 후속 연구

## Comments

- ![[Pasted image 20261123152103.png]]
- ![[Pasted image 20261123151703.png]]
- ![[Pasted image 20261123152514.png]]
- LLM 이 만들어내는 코드의 문제점
	- insecure, 위험 함수 많이 쓴다는 건 너무 다 아는 사실임
1. npm 악성코드는 기존에 없는 문제를 찾으면 괜찮을거같긴한데 어려울거같긴함
2. cross language 단순히 .so만 본다거나 이런 심플한문제보다 기존에 놓친부분 찾으면 재미있을꺼같고
3. Package hallucination은 저 연구가 상당히 많은 부분을 한거같아서 LLM생성코드에 생기는 다른 이슈같은걸 찾는건 재밌어보이긴한데 이미 연구가 엄청많긴할듯??
---