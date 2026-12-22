# K380 AI 정찰 드론 — 라즈베리파이 엣지 추론 기반 실시간 객체 탐지 및 지리 위치추정

**Real-Time Object Detection and Geolocation System for a Low-Cost Reconnaissance Drone Based on Raspberry Pi Edge Inference**

![demo](docs/demo.gif)

K380 쿼드콥터에 탑재한 **Raspberry Pi 4**가 별도 AI 가속기 없이 YOLOv8n으로 사람과 차량을 탐지합니다. 지상 노트북은 영상 프레임에 대응하는 기체 자세와 위치를 이용해 **객체의 위도·경도를 추정**하고 웹 지도에 표시합니다.

> 최종우, 지수환. "라즈베리파이 엣지 추론 기반 저비용 정찰 드론의 실시간 객체 탐지 및 지리 위치추정 시스템." *한국소프트웨어종합학술대회(KSC2026)*, 한국정보과학회, 2026.
> 강원대학교 디지털밀리터리학과

## KSC2026 주요 결과

| 평가 항목 | 결과 |
|---|---|
| Raspberry Pi 4 CPU 순수 추론 | 416×416, NCNN 3스레드에서 **5.92 fps** |
| 비행 중 전체 처리량 | **5.0 fps**, 촬영부터 지상 화면 표시까지 250~500 ms |
| 사람 재현율 (416×416) | COCO 2.0% → VisDrone 추가 학습 **48.0%** (+46.0%p) |
| 모의실험 평균 위치 오차 (3,000회) | 자세 미반영 40.28 m → 자세 반영 3.22 m |
| 실비행 고정 물체의 반복 추정 반경 R50 | 2.39 m → **0.84 m** (약 65% 감소) |
| 실비행 고정 물체의 반복 추정 반경 R90 | 5.88 m → **1.44 m** (약 76% 감소) |
| 주요 부품 비용 | 약 130만 원 (지상 노트북 제외) |

**0.84 m는 같은 지점을 반복 추정했을 때의 산포를 나타냅니다.** 실제 좌표와의 차이는 측량 기준점으로 검증하지 않았습니다.

[하드웨어 없이 체험하기](#demo) · [기체 설치](#onboard) · [실험 및 평가 방법](#evaluation)

<a id="evaluation"></a>
## 실험 및 평가 방법

### 사람 탐지

COCO 사전학습 YOLOv8n을 VisDrone으로 추가 학습했습니다(640×640, 50 epochs, 배치 크기 8). K380 비행 녹화 영상에서 하강·호버링·자동비행 세 구간(고도 7~30 m)을 2 fps로 샘플링했습니다. 72프레임에 걸쳐 사람이 등장한 횟수는 총 200건이며 같은 사람의 반복 등장을 포함합니다.

| 모델과 입력 크기 | TP | FP | 전체 재현율 | 평가 용도 |
|---|---:|---:|---:|---|
| COCO 416×416 | 4 | 0 | 2.0% | 비교 기준 |
| VisDrone 416×416 | 96 | 3 | 48.0% | 기체 탑재 설정 |
| VisDrone 640×640 | 114 | 5 | 57.0% | 녹화 영상 비교 |

전체 재현율은 각 구간의 TP를 합산해 200으로 나눈 값입니다. 탐지 신뢰도 임계값은 0.35이며 중복 박스 제거(NMS)에 IoU 0.45를 적용했습니다. AI 도구(Claude)를 이용해 프레임별 정답과 탐지를 일대일로 대응시켰으며, TP 판정에는 IoU 임계값을 사용하지 않았습니다.

Raspberry Pi 4에서 워밍업 후 NCNN 3스레드로 30회 측정한 평균 순수 추론 처리량은 320×320에서 9.85 fps, 416×416에서 5.92 fps, 640×640에서 2.60 fps였습니다. 320×320은 처리량만 비교했습니다.

### 위치추정과 연구 한계

- LOITER 비행 1회(고도 10~19 m, 약 92초)에서 고정물체 4개를 총 392회 관측했습니다. 녹화 영상에서 SIFT 특징점 매칭으로 고정 물체를 추적하고 비행 로그와 함께 사후 분석했습니다.
- 방법 A는 롤·피치·요를 모두 0°로 가정하고, 방법 B는 프레임 시각의 자세를 반영합니다. 물체별 평균 추정 위치에서 각 추정점까지 거리의 50·90번째 백분위수를 구한 뒤 물체 4개의 중앙값을 보고했습니다.
- K380 평가 영상에 차량이 없어 탐지 성능은 사람에 대해서만 평가했습니다. 사람·차량의 절대 위치 정확도, 객체 높이와 지형 고도 차이에 따른 편향은 검증하지 않았습니다. 지면은 이륙 지점 높이의 평면으로 가정하며 렌즈 왜곡은 보정하지 않습니다.
- 두 평가용 영상은 고정 노출과 선명 프레임 선택을 적용하기 전에 촬영했습니다. 아래 영상 설정 예시의 효과는 이 결과로 판단할 수 없습니다.

### 대시보드 해석

[위치추정 모듈](ground/geolocate.py)의 오차 반경은 GPS·자세·영상 좌표 오차를 가정해 계산한 참고값입니다. 실비행 R50·R90과는 다른 값이며 실제 오차를 보장하지 않습니다.

[지상국](ground/ground_station.py)은 같은 클래스의 탐지 결과를 통합할 때 기본 거리 6 m와 두 추정 오차 중 작은 값의 1.5배 중 큰 쪽을 기준으로 사용합니다. 기본 설정에서는 2회 이상 관측된 객체를 목록에 표시합니다.

## 시스템 구성

```
[카메라 모듈 3] → [라즈베리파이 4] YOLOv8n(VisDrone, NCNN) 탐지
                        │  UART ── [KOAFC 비행제어기 / ArduPilot]
                        │  탐지 박스 + 프레임 시각 자세 (Wi-Fi / LTE)
                        ▼
              [지상 노트북] ground_station.py
                 · 카메라 광선 × 지면 교점으로 위경도 계산
                 · 객체 묶기, 감시구역 경보, 스냅샷, 보고서
                        ▼
              웹 대시보드 http://localhost:5000 (영상 · 지도 · 객체 목록)
```

| 구분 | 내용 |
|---|---|
| 기체 | K380 조립 쿼드콥터, KOAFC(ArduPilot), 433 MHz 텔레메트리 |
| 온보드 | Raspberry Pi 4, Raspberry Pi Camera Module 3, mavlink-router |
| 모델 | YOLOv8n — COCO 사전학습 → VisDrone 추가학습 → NCNN 변환 (416 / 640) |
| 지상국 | Python (aiohttp, pymavlink), Leaflet 지도 대시보드 |

## 기체 사진

| 완성된 K380 AI 정찰 드론 | 자동비행 시험 |
|---|---|
| ![K380](docs/images/k380_complete.jpg) | ![flight](docs/images/k380_flight_air.jpg) |
| **이륙 (ArduPilot AUTO 미션)** | **기체 조립** |
| ![takeoff](docs/images/k380_flight_ground.jpg) | ![assembly](docs/images/k380_assembly.jpg) |
| **카메라 모듈 3 전용 마운트** | **방진 카메라 마운트 (3D 프린팅·카본)** |
| ![camera](docs/images/camera_mount.jpg) | ![vibration](docs/images/vibration_mount.jpg) |
| **비행제어기(ArduPilot) 배선** | **벤치 통합 시험 — 비행제어기·파이·지상국** |
| ![fc](docs/images/fc_wiring.jpg) | ![bench](docs/images/bench_test.jpg) |

## 폴더 구조

```
onboard/   라즈베리파이 탐지 노드 설정·자동 실행 스크립트
ground/    지상국 서버, 위치추정, 리플레이 분석, 보고서
ground/web 웹 대시보드 (HTML/JS/CSS, Leaflet)
models/    VisDrone 학습 YOLOv8n NCNN 모델 (best416_ncnn, best640_ncnn)
docs/      시연 GIF, 기체 사진(docs/images)
```

<a id="demo"></a>
## 지상 대시보드 시뮬레이션 실행 방법 (Windows/macOS/Linux)

```bash
git clone https://github.com/CHOI-jon/k380-recon-drone.git
cd k380-recon-drone/ground
python -m pip install -r requirements-ground.txt
python ground_station.py --sim-telem --sim-pi      # Windows는 run_sim.bat
```
브라우저에서 http://localhost:5000 을 열면 모의 비행 데이터와 가상 탐지 결과로 지도와 객체 목록이 채워집니다.
본 시뮬레이션은 지상 대시보드의 동작 확인을 위한 기능으로, 가상 비행 데이터 및 객체 탐지 결과를 사용하며 논문의 실험 결과와는 무관합니다.

## 실제 운용

<a id="onboard"></a>
### 1) Raspberry Pi 4

Raspberry Pi OS 64-bit에서 처음 설치하는 예시입니다. 이미 저장소를 복제했다면 해당 저장소 최상위 폴더에서 설치를 진행합니다. 기존 설치를 갱신할 때는 `~/pi/detector.env`와 모델을 먼저 백업하세요.

```bash
sudo apt update
sudo apt install git python3-venv python3-picamera2 python3-opencv ffmpeg
git clone https://github.com/CHOI-jon/k380-recon-drone.git
cd k380-recon-drone
python3 -m venv --system-site-packages ~/visionenv
source ~/visionenv/bin/activate
python3 -m pip install -r onboard/requirements-pi.txt
python3 -m pip check
python3 -c "import aiohttp, cv2, ncnn, numpy, picamera2, pymavlink"

mkdir -p ~/pi ~/vision/models
cp -r onboard/. ~/pi/
cp -r models/best416_ncnn ~/vision/models/
```

카메라 연결을 확인하고 비행제어기의 MAVLink 데이터가 mavlink-router 등을 통해 UDP 14551로 전달되도록 구성합니다. 아래 명령은 저장소의 기본 영상 설정으로 실행합니다.

```bash
source ~/visionenv/bin/activate
python3 ~/pi/detector_node.py --model ~/vision/models/best416_ncnn \
    --imgsz 416 --threads 3 --mavlink udpin:127.0.0.1:14551
```

| 영상 처리 조건 | 노출 시간 | 선명 프레임 선택 |
|---|---|---|
| 논문 평가 영상 촬영 시점 | 고정 노출 적용 전 | 미적용 |
| 공개 코드 기본값 | 자동 (0) | 최근 4프레임 |
| 포스터의 흐림 저감 설정 예시 | 약 1/668초 (1,497 µs) | 최근 6프레임 |

- 포스터의 설정을 요청하려면 위 실행 명령 끝에 `--shutter-us 1497 --sharp-window 6`을 추가합니다. 실제 노출 시간은 카메라 기록에서 확인합니다. 선택 기능을 끄는 옵션은 `--sharp-window 1`입니다.
- 영상과 위치·자세 CSV를 시동 상태에서만 녹화하려면 `--record ~/rec --record-armed`를 추가합니다.
- 자동 실행은 수동 실행을 종료한 뒤 `~/pi/detector.env`의 모델·저장 경로·추가 옵션을 확인하고 `bash ~/pi/install_autostart.sh`로 설치합니다. 스크립트가 서비스를 등록하고 탐지 노드를 재시작합니다. 설치 후에는 복사된 `~/pi/detector.env`를 수정하고 `sudo systemctl restart detector`로 반영합니다.

### 2) 지상 노트북

빠른 시작과 같이 지상국 의존성을 설치한 뒤 저장소 최상위 폴더에서 시작합니다. 아래 두 명령 중 연결 방식에 맞는 하나를 선택하고 IP와 포트를 실제 환경에 맞게 변경합니다.

```bash
cd ground
# 433 MHz 텔레메트리와 파이 영상을 함께 수신
python ground_station.py --com COM5 --baud 57600 --pi 192.168.1.20
# 파이를 통해 텔레메트리도 수신
python ground_station.py --pi 192.168.1.20 --telem-from-pi
```
- Mission Planner는 UDP 14550으로 동시 연결
- (선택) AI 정찰 보고서: 환경변수 `ANTHROPIC_API_KEY` 설정 시 Claude 보고서, 없으면 규칙 기반 보고서
- 실내 시험: `--bench-alt 10 --home-fallback --home <위도>,<경도>`

## 검증된 환경
- 라즈베리파이 4 (Raspberry Pi OS 64-bit), Python 3, ultralytics, NCNN
- 노트북: numpy 1.26.4 · opencv-python 4.10.0.84 · torch 2.8.0 CPU (기존 Windows 시험 환경에서 torch 2.9 이상 사용 시 `c10.dll` 오류)

## 라이선스
[AGPL-3.0](LICENSE). 탐지 모델은 Ultralytics YOLOv8(AGPL-3.0)을 기반으로 학습했습니다.
관련 소프트웨어 및 데이터셋: [ArduPilot](https://ardupilot.org), [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics), [ncnn](https://github.com/Tencent/ncnn), [VisDrone](https://github.com/VisDrone/VisDrone-Dataset), [Leaflet](https://leafletjs.com).

## 연구 지원
- 본 연구는 2026년도 과학기술정보통신부 및 정보통신기획평가원의 'SW중심대학사업' 지원을 받아 수행되었음(2025-0-00058).
