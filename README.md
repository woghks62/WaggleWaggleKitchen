# 🍳 와글와글 키친 (Waggle Waggle Kitchen)

![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=flat-square)

<p align="center">
  <img width="600" alt="Title" src="https://github.com/user-attachments/assets/adc60270-fe11-43ab-8d9f-f175318dfcde" />
</p>

와글와글 키친은 Overcooked를 레퍼런스로 제작한 2인 요리 게임입니다.
컨베이어 벨트에서 재료를 가져와 음식을 조합하고, 주문서에 맞는 요리를 완성하여 점수를 획득합니다.
협동 모드와 경쟁 모드를 통해 서로 다른 플레이 방식을 경험할 수 있습니다.

## 📋 프로젝트 정보

| 항목 | 내용 |
| --- | --- |
| 프로젝트명 | 와글와글 키친 |
| 장르 | 3D 요리 시뮬레이션 |
| 레퍼런스 | Overcooked |
| 개발 기간 | 2026.10.01 ~ 2026.10.11 |
| 개발 인원 | 4인 |
| 개발 엔진 | Unity 2022.3 LTS |
| 개발 언어 | C# |
| 플랫폼 | PC (Windows) |
| 버전 관리 | Git / GitHub |
| 협업 도구 | Slack / Notion / Google Sheets |

## 📥 게임 다운로드

- [Wagle Wagle Kitchen v1.0.2 다운로드](https://github.com/KimJaeSeongJade/mp15-ToyTeam-05/releases/tag/1.0.2)

## 🎮 게임 플레이

### 협동 모드 (Co-op Mode)

두 플레이어가 협력하여 제한 시간 내에 주문서에 맞는
음식을 완성하고 점수를 획득하는 모드입니다.

<p align="center">
  <img width="600" alt="협동 모드" src="https://github.com/user-attachments/assets/526e6a31-7f03-4e83-85b1-acc3037b6750" />
</p>


### 경쟁 모드 (Versus Mode)

두 플레이어가 각자 음식을 조합하고 주문을 완료하여,
제한 시간 내에 더 높은 점수를 획득하는 것을 목표로 합니다.

<p align="center">
  <img width="600" alt="경쟁 모드" src="https://github.com/user-attachments/assets/d778b552-caaa-4ea7-aa79-f53d877c3736" />
</p>

## ⚙️ 주요 기능

- **플레이어 조작 및 상호작용**
  - 8방향 이동 및 음식 획득, 배치, 조합

- **음식 및 레시피 시스템**
  - 여러 재료를 조합하여 새로운 음식 생성
  - 레시피에 따른 음식 조합 판정

- **컨베이어 벨트 시스템**
  - 게임 모드에 따른 식재료 자동 공급

- **주문 및 점수 시스템**
  - 주문서에 맞는 음식 제출 및 점수 획득

- **게임 모드**
  - 2인 협동 모드 및 경쟁 모드
  - 제한 시간에 따른 게임 진행 및 결과 판정

- **사운드 시스템**
  - BGM 및 효과음 재생
  - 볼륨 조절 및 설정값 유지
 

## 👨‍💻 담당 역할 및 구현 기능

### 음식 및 레시피 시스템
- 음식 데이터 관리 구조 설계
- 인터페이스 기반 음식 상호작용 구현
- 재료 ID를 활용한 레시피 판정 로직 구현
- 기존 2개 재료 조합에서 3개 재료 조합까지 지원하도록 레시피 시스템 확장
  
### 음식 스폰 및 오브젝트 풀링
- 게임 모드에 따른 음식 스폰 로직 구현
- Queue를 활용한 재료 공급 순서 관리
- 컨베이어 벨트를 통한 음식 공급 구현
- 오브젝트 풀링을 활용한 음식 오브젝트 재사용

### 게임 진행 시스템
- 타이틀 화면 및 게임 모드 선택 구현
- 게임 시작 카운트다운 및 제한 시간 관리
- 게임 종료 및 결과 화면 구현
- 씬 전환 및 게임 재시작 구현

### 사운드 시스템
- AudioMixer를 활용한 BGM 및 효과음 관리
- 슬라이더를 통한 볼륨 조절 구현
- 씬 전환 시 사운드 설정값 유지


## 🛠️ 핵심 기술 및 설계

### 1. 인터페이스 기반 상호작용 구조

- `IInteractable`, `IInteractor`, `IHoldable` 등의 인터페이스를 활용하여 상호작용 구조 설계
- 플레이어가 개별 오브젝트의 구체적인 타입에 의존하지 않도록 구현
- 새로운 상호작용 오브젝트가 추가될 때 기존 플레이어 코드의 변경을 최소화

### 2. 확장성을 고려한 레시피 시스템

- 재료 ID를 정렬하여 조합 순서에 관계없이 동일한 레시피를 판정하도록 구현
- 재료의 조합 정보를 Key로 활용하여 완성된 음식 데이터 탐색
- 기존 2개 재료 조합에서 3개 재료 조합까지 확장할 수 있도록 구조 개선

### 3. Queue 기반 음식 스폰 시스템

- Queue를 활용하여 컨베이어 벨트에서 공급할 재료의 순서를 관리
- 협동 모드와 경쟁 모드에 따른 음식 공급 방식 구현
- 음식 스폰 순서와 위치를 제어하여 게임 모드별 재료 공급 구조 구성

### 4. 오브젝트 풀링

- 반복적으로 생성되고 제거되는 음식 오브젝트에 오브젝트 풀링 적용
- 음식 종류별로 독립적인 Pool을 구성하여 관리
- 오브젝트의 활성화 및 비활성화를 통한 재사용으로
  반복적인 Instantiate 및 Destroy 호출 감소

### 5. AudioMixer 기반 사운드 관리

- AudioMixer를 활용하여 BGM과 효과음의 볼륨을 분리하여 관리
- 슬라이더의 선형 값을 로그 스케일로 변환하여 볼륨 제어
- 씬 전환 이후에도 기존 볼륨 설정값이 유지되도록 구현


## 📝 개발 기록

프로젝트의 상세한 설계 과정, 기술적 구현, 문제 해결 및 회고는
아래 개발 기록에서 확인할 수 있습니다.

| 구분 | 주요 내용 | 링크 |
| --- | --- | --- |
| 1편 | 프로젝트 소개 및 기획 | [Velog](https://velog.io/@woghks62/unity-team-project-waglewagle-kitchen-01) |
| 2편 | 음식 및 레시피 시스템 | [Velog](https://velog.io/@woghks62/unity-team-project-waglewagle-kitchen-02) |
| 3편 | 음식 스폰 및 오브젝트 풀링 | [Velog](https://velog.io/@woghks62/unity-team-project-waglewagle-kitchen-03) |
| 4편 | 사운드 시스템 | [Velog](https://velog.io/@woghks62/unity-team-project-waglewagle-kitchen-04) |
| 5편 | 프로젝트 회고 | [Velog](https://velog.io/@woghks62/unity-team-project-waglewagle-kitchen-05) |
