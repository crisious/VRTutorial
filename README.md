# VRTutorial

**Unity VR 인터랙션 · 핸드 트래킹 실습 프로젝트**

Unity 2021 LTS 환경에서 물리 기반 손 상호작용, 그랩·등반·차량 탑승, Meta Quest 핸드 트래킹 및 포즈 블렌딩을 실습하고 검증한 VR 스터디 저장소입니다.

[실습 구성](#실습-구성) · [주요 테스트 씬](#주요-테스트-씬) · [개발 환경 및 열기](#개발-환경-및-열기)

## 실습 구성

1. **물리 기반 VR 상호작용 (`BNG Framework`)**: [`VR_Tutorial_2021/Assets/BNG Framework/`](VR_Tutorial_2021/Assets/BNG%20Framework/)를 중심으로 그랩 포인트(`Grabbable`), 레버·버튼 조작, 등반(`Climbable`), 리지드바디 플레이어 이동과 캐릭터 IK를 다룹니다.
2. **핸드 포저 및 Quest 핸드 트래킹 (`HandPoser`)**: 손가락 관절 매핑(`BoneMapping`), 자동 포즈 피팅(`AutoPoser`), 포즈 블렌딩(`HandPoseBlender`)을 통해 오브젝트 형태에 자연스럽게 감기는 손 포즈를 실험합니다.
3. **Oculus Interaction 샘플 분석**: [`VR_Tutorial_2021/Assets/Oculus/Interaction/`](VR_Tutorial_2021/Assets/Oculus/Interaction/)에서 원거리 집기(Distance Grab), 레이·포크(Poke) UI 조작, 핸드 제스처 인식 구조를 비교 학습합니다.

## 주요 테스트 씬

| 분류 | 씬 경로 (`VR_Tutorial_2021/Assets/...`) | 실습 내용 |
| --- | --- | --- |
| **코어 VR 데모** | `BNG Framework/Scenes/XR Demo.unity` | 무기·소품 그랩, 슬라이더·레버·버튼 물리 상호작용 |
| **물리 핸드 & 플레이어** | `BNG Framework/Scenes/Physics Hands.unity` · `Rigidbody Player.unity` | 충돌체 기반 물리 손 제어 및 리지드바디 이동 |
| **핸드 포저 & 트래킹** | `BNG Framework/HandPoser/Scenes/HandPoser.unity` · `Quest Hand Tracking.unity` | 커스텀 손 포즈 편집 및 컨트롤러 없는 핸드 트래킹 |
| **XRIT 연동** | `BNG Framework/Integrations/XR Interaction Toolkit/XRIT Example.unity` | Unity XR Interaction Toolkit 통합 테스트 |
| **Oculus 샘플** | `Oculus/Interaction/Samples/Scenes/Examples/HandGrabExamples.unity` 외 8종 | HandGrab · DistanceGrab · Gesture · Poke · Ray 예제 |

## 개발 환경 및 열기

| 항목 | 사양 |
| --- | --- |
| **Unity 버전** | `2021.3.5f1` |
| **프로젝트 루트** | [`VR_Tutorial_2021/`](VR_Tutorial_2021/) (저장소 루트가 아닌 하위 폴더를 Unity Hub에서 열기) |
| **주요 패키지** | `com.unity.xr.management` (`4.2.0`) · `com.unity.xr.oculus` (`3.0.2`) · `com.unity.inputsystem` (`1.3.0`) |
