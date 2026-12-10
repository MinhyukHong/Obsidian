---
review date: 2026-12-10
conference: ASE 2025
reading: true
done:
summary:
---
## Abstract

- WASM component model은 기존 WASM 모듈과 다르게, 다양한 프로그래밍 언어에서 WASM으로 컴파일된 소프트웨어 간의 동작을 가능하게 한다.
- 컴포넌트는 binding 코드의 일반적인 모듈을 필수로 감싸는데, 이 binding 코드는 WebAssembly Interface Type (WIT) binding generator로 생성된다.
- 하지만 바인딩 코드 생성에서 에러는 해결이 어려운 런타임 에러로 이어진다. (crash, silent data corruption)
- WASM 테스팅에 대한 기존 연구들은 ==WASM 컴파일러나 런타임의 버그를 찾는 데 집중==했고, 바인딩 코드를 생성함에 있어 잠재적으로 발생하는 버그는 간과했다.
- 이 논문에서는 두 가지 WIT 바인딩 생성기(wit-bindgen, wit-bindgen-go)에 대해 랜덤 테스트를 진행한다.
- 
---


## Discussion

- 