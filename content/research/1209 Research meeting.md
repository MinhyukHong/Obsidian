---
Date: 2026-12-09
topic:
in progress: true
done:
summary:
---
## Next Topic

**1. FFI 경계에서 일어나는 메모리 소유권・객체 수명 오류**
- FFI 경계 = vulnerable source
- 대형 기관: 악성 패키지 탐지, SLSA, Rust-C, etc.
	- [FFIChecker](https://www.cse.cuhk.edu.hk/~cslui/PUBLICATION/ESORIC-22.pdf), [SafeFFI](https://www.usenix.org/system/files/usenixsecurity26-braunsdorf.pdf)
- JS-C/C++, Python-C/C++ native extension의 소유권・수명 문제는 기존 연구에서 거의 비어 있음
	- Why?: garbage collector는 마지막 사용 이후 객체를 언제든 수거할 수 있어서, native 쪽이 그 메모리를 아직 쓰고 있어도 먼저 해제할 수 있음
	- Rust-C는 둘 다 수동/정적이지만, JS-C는 GC 타이밍 자체가 비결정적이라서 Rust용 기법이 그대로 넘어오지 않음. → 어렵고 도구가 없음
- 기존 연구 & 놓친 지점
	- native = known CVE vuln library ([PyXsieve](https://arxiv.org/html/2603.18693v1), [INSIGHT](https://dl.acm.org/doi/epdf/10.1145/3551349.3556921))
	- memory-safety sink (CHARON, XBind)
	- ⇒ 두 언어 런타임 사이의 수명 계약을 모델링하는 연구의 부재:
		- Garbage Collector 조기 수거 UAF (xorshift128plus, pulsar)
		- 경계를 넘는 참조계수 에러
		- finalizer 순서 버그
	- C/C++ 코드에 sink가 있는지 여부가 아니라, binding layer의 핸들 스코프, ObjectWrap, 참조계수, finalizer 같은 상호작용을 함께 고려해야 함(binding layer semantics)
- ==🔴Risk==
	- 동적 분석
	- 런타임 요소
	- GT 수집

**2. Binding 생성기가 유발하는 취약점**
- napi, pybind11, cython, SWIG
- 선행 연구 ASE '25 (https://ieeexplore.ieee.org/document/11334429)
	- 기존 Wasm 연구가 컴파일러, 런타임에만 집중해서 바인딩 코드 생성 버그를 간과
		→ Wasm에서 WIT 바인딩 생성기 버그를 테스트로 탐지
- 이와 같은 연구 공백이 JS, Python(napi, pybind) 생태계에 존재
- 고민: Xbind에서 했던 exploitability 같은 보안 쪽보다는 SE 쪽과 가까운 것 같음
- GT 수집 good
---


## Comments

- ==Real-World 사례==
- 2번 구체화
	- 어떤 과정, 왜, 어떤 취약점
	- 어떤 걸 분석?
- JS를 다시 하는 게 득/실?
	- Python
- 비교할 tool
- [ASE 2025](https://ieeexplore.ieee.org/document/11334429) : 생성기 버그를 봤지만 WASM WIT 한정
- [PLDI 2009](https://www-new.llvm.org/pubs/2009-06-PLDI-LibraryBindings.pdf) : binding을 정확하게 생성하는 기법. 생성기의 버그나 보안을 확인하지 않음
- [Jinn](https://www-new.llvm.org/pubs/2009-06-PLDI-LibraryBindings.pdf) : JNI와 Python/C의 손으로 쓴 FFI 규칙 위반을 잡음. napi, pybind 없던 시절
- [S&P 2017](https://www.ieee-security.org/TC/SP2017/papers/16.pdf) : Node와 Chrome 엔진 코어의 손으로 쓴 binding 버그. 패키지 생태계의 자동 생성 binding은 아님
---