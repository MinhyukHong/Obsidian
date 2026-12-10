---
review date: 2026-12-10
conference: ASE 2025
reading: true
done:
summary:
---
### Prior Knowledge

- WebAssembly(WASM): C/C++, Rust 등으로 작성한 코드를 미리 컴파일한 바이너리 바이트코드 `.wasm`으로 만들어, 웹 브라우저나 런타임의 가상 머신에서 네이티브에 가까운 속도로 실행하는 기술. JavaScript를 대체하기보다는 무거운 연산을 맡아 JavaScript와 함께 동작한다.
- WIT(WebAssembly Interface Types): 웹어셈블리 컴포넌트 모델에서 컴포넌트 간에 주고받는 데이터와 함수 계약을 정의하는 인터페이스 정의 언어(IDL). 기존 core Wasm이 숫자 위주의 단순 타입만 지원하던 한계를 넘어, 문자열이나 복합 구조를 언어에 구애받지 않고 안전하게 주고받게 해준다.
	- 인터페이스(interface): 컴포넌트가 외부에서 가져오거나(import) 외부로 내보내는(export) 함수와 타입의 묶음
	- 월드(world): 특정 실행 환경이나 용도에 맞는 import와 export 집합을 정의한 계약 단위 (e.g., `wasi:cli/command`)
	- 패키지(package): 여러 인터페이스와 월드를 묶어 버전 관리 및 재사용을 돕는 단위
---

## Abstract

- WASM component model은 기존 WASM 모듈과 다르게, 다양한 프로그래밍 언어에서 WASM으로 컴파일된 소프트웨어 간의 동작을 가능하게 한다.
- 컴포넌트는 binding 코드의 일반적인 모듈을 필수로 감싸는데, 이 binding 코드는 WebAssembly Interface Type (WIT) binding generator로 생성된다.
- 하지만 바인딩 코드 생성에서 에러는 해결이 어려운 런타임 에러로 이어진다. (crash, silent data corruption)
- WASM 테스팅에 대한 기존 연구들은 ==WASM 컴파일러나 런타임의 버그를 찾는 데 집중==했고, 바인딩 코드를 생성함에 있어 잠재적으로 발생하는 버그는 간과했다.
- 이 논문에서는 두 가지 WIT 바인딩 생성기(wit-bindgen, wit-bindgen-go)에 대해 랜덤 테스트를 진행한다.
- 본 연구의 시스템은 WIT 바인딩 생성기를 다양한 WASM 컴포넌트를 생성하기 위해 사용하고, 이는 서로 다른 하이 레벨 언어로 작성된 프로그램에서 동일하게 동작한다.
- 만약 컴포넌트의 런타임이 다르게 동작한다면 생성된 바인딩 중 하나에서 버그가 있는 것으로 판단한다.
- 본 연구의 프레임워크를 사용하여 wit-bindgen과 wit-bindgen-go에서 7개의 코드 생성 결함을 발견했다.
---


## 3. Methodology

- 하이레벨에서 프레임워크는 다음 단계를 반복한다:
	1. 유효한 WIT 테스트 케이스가 랜덤 생성된다.
	2. 테스트 케이스는 wit-bindgen과 wit-bindgen-go에 제공되고, 각 타겟 언어의 바인딩 코드를 아웃풋으로 낸다. (C, Rust, and Go)
	3. 생성된 바인딩으로부터 Wasm 컴포넌트가 만들어진다.
	4. 컴포넌트가 실행되고 그 동작이 비교되면서 생성된 바인딩에서 결함이 있는지 탐지한다.
 - WIT 바인딩 생성기에 대한 랜덤 differential testing 프레임워크를 만드는 challenges:
	 1) 랜덤으로 유효한 WIT 정의를 얻는 것
	 2) 임의의 인터페이스에서 Wasm 컴포넌트를 실행하는 것
	 3) 임의의 바인딩을 정확히 구현하는 소스 프로그램을 얻는 것
	 4) 실행 시에 동등하게 동작할 것으로 기대되는 컴포넌트를 만드는 것
	 5) 테스트 파이프라인과 결함 발견 시의 기록을 자동화하는 것
	 6) 버그를 트리거하는 테스트 케이스를 증명, 축소, 레포트하는 것
---

### **A. WIT Generation**

- 단일 컴포넌트의 인터페이스를 설명하는 WIT world 정의가 주어지면, WIT 바인딩 생성기는 바인딩 코드를 생성하고, 이 코드는 타겟 프로그래밍 언어에서 정의를 구현한다.
- WIT 바인딩 생성기를 랜덤하게 테스트하기 위해서는 random world definitions를 얻는 방법이 필요하다 (Challenge 1).
- Goal: WIT 바인딩 생성기로 생성되는 바인딩 코드의 결함을 찾는 것. (단순히 WIT 파일을 파싱하고 검증하는 생성기 메커니즘을 테스트하는 것이 아님)
- 그러므로 본 연구에서는 유효한 world 정의를 얻어야 한다.
	- Fortunately, 이 목적을 위한 도구가 존재한다.
	- Wit-smith는 유효한 WIT 파일을 생성하는 도구이다.
- 본 연구의 테스트 프레임워크에서는 Challenge 1을 위해 wit-smith를 적용하고 그 아웃풋을 다룬다.
- 유효한 WIT world 정의의 경우, 이를 구현하는 컴포넌트를 만들 수 있다. 하지만 임의의 인터페이스를 구현하는 컴포넌트는 있는 그대로 실행할 수는 없다.
	- 왜냐하면 코드를 작성할 시에, 컴포넌트 실행을 지원하는 Wasm 런타임은 Wasmtime이다.
	- Wasmtime은 *run* 이라는 이름의 단일 함수의 (1) import와 (2) export가 없는 컴포넌트만 승인한다. 이 단일 함수는 실행의 entry point 역할을 한다.
- 이를 해결하기 위해 본 연구에서는 Wasm 컴포넌트들이 조립 가능하다는 사실을 이용한다.
- Example
	- 임의의 인터페이스를 구현하는 world *foo*를 테스트한다면, 두 가지 world로부터 정보를 얻는다.
	- 첫째, foo와 동일한 import를 가지며 entry-point 함수 run만을 export하는 *driver*라는 이름의 world를 정의한다.
	- 둘째, driver의 imports를 export하면서 자신의 import는 아무것도 없는 *target*이라는 이름의 world를 정의한다. → target은 driver의 종속성을 충족한다.
	- 각 world 정의(driver, target)를 구현할 수 있는 Wasm 컴포넌트를 만들 수 있다.
	- 두 컴포넌트를 조합하면 Wasmtime을 사용하여 실행되는 컴포넌트를 만든다. → imports가 없고 exports *run*만 존재한다.
- Wasm 컴포넌트를 조합하기 위해 WAC(WebAssembly Composition)을 사용한다.
- ![Figure 1](WIT_F2.png)
- Figure 2는 임의의 world 정의로부터 실행 가능한 컴포넌트를 만드는 방법론을 설명한다.
- world가 '테스트 가능하다'고 판단하려면 적어도 하나 이상의 함수를 import해야 한다.
- 위 과정을 구현하기 위해 본 연구에서는 테스팅 파이프라인의 다음 단계로 넘어갈 수 있는 WIT 테스트 케이스를 생성하는 도구인 *Atlas*를 개발했다. (Rust로 작성된 command line application)
	1) wit-smith로 WIT 테스트 케이스 $t$를 생성한다.
	2) $t$가 테스트 불가능한 world나 WIT이 지원하지 않는 feature를 사용한다면 step 1로 돌아간다.
	3) 랜덤한 $t$에서 테스트 가능한 world $w$를 선정한다.
	4) $w$만 남기고 $t$에서 모든 world 정의를 삭제한다.
	5) 필요 시 $w$의 타입 정의를 변경한다.
	6) $w$를 driver나 target의 정의로 대체한다.
	7) 무결성 검증 함수를 import하기 위해 $t$의 각 world를 변경한다.
	8) $t$ 상단 주석에 $t$를 생성하는 데 사용된 시드를 삽입한다.
	9) $t$를 출력한다.
- 생성된 테스트 케이스가 적합하다면, Atlas에서 처리하여 출력한다.
- 적합하지 않다면, Atlas는 제공된 시드를 사용하여 테스트 케이스를 생성하지 못한다는 것을 나타낸다.
- 아무런 시드가 제공되지 않는다면 Atlas는 Rust 런타임 시스템으로부터 얻은 반복적으로 랜점 시드를 사용하여 적합한 케이스가 만들어질 때까지 테스트 케이스를 생성한다.
---

### *B. Source Program Generation*
