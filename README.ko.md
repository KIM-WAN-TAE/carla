# CARLA · Python에서 시뮬레이터까지

`carla` · `master` · [영문 README](README.md) · [빠른 실행](#빠른-실행)

<a name="system-architecture"></a>

## 시스템 아키텍처

**한국어** · [English](README.md#system-architecture)

지도 조회는 요청에 대한 응답으로 끝나지만 카메라 영상은 별도 스트림으로 계속 도착합니다. **지도만 보이고 영상이 없다면** 카메라 생성과 수신 함수 등록부터 확인할 수 있습니다.

[![CARLA · 지도 조회와 카메라 스트림의 통신 경로](docs/architecture/system.ko.svg)](docs/architecture/system.ko.svg)

<details>
<summary>단계별 동작 설명</summary>

1. **서버 연결** · Unreal 서버가 시뮬레이션 세계와 차량·센서의 상태를 관리합니다. Python 클라이언트는 서버 주소와 포트로 연결해 현재 세계를 요청합니다.
2. **요청과 응답** · Python 호출이 C++ 라이브러리인 LibCarla를 거쳐 원격 호출로 전달됩니다. `config.py --inspect`로 지도와 서버 버전을 읽으면 이 왕복 경로를 확인할 수 있습니다.
3. **센서 수신** · 카메라를 생성하고 수신 함수를 등록하면 시뮬레이션이 생성한 프레임이 별도 스트림으로 돌아옵니다. 지도는 보이는데 영상이 없다면 센서 생성과 수신 함수 등록을 확인합니다.

</details>

<details>
<summary>세부 처리 흐름 보기 · Mermaid</summary>

```mermaid
flowchart TD
    A["Python client"] -->|API call| B["LibCarla"]
    B -->|RPC| C["Unreal server"]
    C --> D["World and actors"]
    D --> E["Sensor stream"]
    E -->|frames| A
    classDef source fill:#f3f7fb,stroke:#96b9de,color:#18324e,stroke-width:2px
    class A source
    classDef operation fill:#e0eaf5,stroke:#709fd2,color:#18324e,stroke-width:2px
    class B,C operation
    classDef result fill:#22466d,stroke:#22466d,color:#ffffff,stroke-width:2px
    class D,E result
```

</details>

<details>
<summary>관련 소스와 인터페이스</summary>

[`config.py`](PythonAPI/util/config.py) · [`Client.cpp`](PythonAPI/carla/source/libcarla/Client.cpp) · [`Client.cpp`](LibCarla/source/carla/client/detail/Client.cpp) · [`CarlaServer.cpp`](Unreal/CarlaUE4/Plugins/Carla/Source/Carla/Server/CarlaServer.cpp)

</details>

## 빠른 실행

<details>
<summary>이 브랜치 내려받기</summary>

```bash
git clone --branch master --single-branch https://github.com/KIM-WAN-TAE/carla.git
cd carla
```

</details>

저장소 루트에서 실행합니다.

```bash
python3 -m py_compile PythonAPI/util/config.py PythonAPI/examples/manual_control.py
```

Python 3에서 두 진입점의 문법을 확인합니다. 성공하면 출력 없이 종료합니다. 서버나 센서 스트림을 시작하지 않습니다.

[전체 실행 환경과 기여 내역](README.md)
