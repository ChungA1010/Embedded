# 가족 감정 케어 IoT 시스템

식탁 등 공용 공간에서 두 사람의 착석을 감지하고, 사진·대화·온습도를 바탕으로 분위기를 추정해 대화 문구와 음악을 제공하는 프로토타입입니다. 온도에 따른 에어컨 제어도 지원합니다.

## 핵심 기능

- **착석 감지**: Arduino A/B의 초음파 센서로 각 좌석의 착석 여부를 확인합니다.
- **사진·음성 수집**: 두 좌석 모두 착석하면 Raspberry Pi가 좌석별 사진을 촬영하고 5초간 음성을 녹음합니다.
- **AI 분위기 분석**: Colab 서버에서 Whisper로 음성을 텍스트로 변환하고, Qwen 계열 시각언어 모델로 사진·대화·온습도를 종합해 분위기를 추정합니다.
- **문구·음악 출력**: 기쁨, 평온, 피곤, 슬픔, 화남의 다섯 분위기에 맞춰 대화 문구를 화면에 표시하고 음악을 재생합니다.
- **에어컨 제어**: 온도가 25℃ 이상이면 ON, 20℃ 이하면 OFF 명령을 생성하며, 중간 구간에서는 이전 상태를 유지합니다. Arduino B가 명령을 받아 적외선 신호를 전송합니다.

## 처리 파이프라인

```mermaid
flowchart TD
    A[Arduino A: 온습도·좌석 A 감지] --> M[oneM2M / Mobius]
    B[Arduino B: 좌석 B 감지] --> M
    M --> T[Raspberry Pi: 두 좌석 착석 확인]
    T --> C[좌석별 사진 촬영 → 음성 녹음]
    C -->|HTTP POST /decide| AI[Colab: 음성 인식·분위기 분석]
    M -->|최신 온습도| AI
    AI --> D[대화 문구·분위기·에어컨 명령 생성]
    D --> CMD[Mobius cmd 컨테이너]
    CMD -->|MQTT 알림| OUT[Raspberry Pi: 화면·음악 출력]
    CMD -->|HTTP 폴링| IR[Arduino B: 에어컨 IR 제어]
```

수집 진입점은 `mic_camera_lcd_pipeline/trigger_final.py`입니다. 현재는 착석을 기다린 뒤 촬영·녹음·서버 요청을 한 번 수행하고 종료합니다. 화면·음악 수신 프로그램인 `lcd_speaker.py`는 별도로 실행합니다.

## 프로젝트 구조

```text
.
├── AI/
│   └── Qwen_Qwen3_VL_32B_Instruct-3.ipynb  # AI 추론·STT·FastAPI 서버
├── arduino/
│   ├── oneM2M_nodeA/
│   │   ├── oneM2M_nodeA.ino               # 온습도·좌석 A 데이터 전송
│   │   └── secrets.h                     # 네트워크·인증 설정
│   └── oneM2M_nodeB/
│       ├── oneM2M_nodeB.ino               # 좌석 B 데이터 전송·IR 제어
│       └── secrets.h
└── mic_camera_lcd_pipeline/
    ├── trigger_final.py                  # 착석 확인 → 수집 → 서버 전송
    ├── capture_v2.py                     # 좌석별 이미지 캡처·JSON 저장
    ├── record_wav_only.py                # 마이크 WAV 녹음
    ├── send_wav_to_server.py             # 저장된 WAV 전송·음량 계산
    ├── rpi_buffer_trigger_v3.py           # 최근 사진·음성 데이터 선택·전송
    └── lcd_speaker.py                    # MQTT 수신·화면 표시·음악 재생
```

## 주요 기술

- **하드웨어**: Arduino UNO R4 WiFi, Raspberry Pi, DHT11, HC-SR04, 카메라, 마이크, 화면, 스피커, IR 송신기
- **소프트웨어**: Arduino C/C++, Python, OpenCV, Tkinter, PyTorch, Transformers, Whisper, FastAPI
- **통신**: oneM2M/Mobius, HTTP(S), MQTT, ngrok

## 현재 상태

장치와 외부 서비스 설정이 필요한 실험용 코드입니다. 실행 전 Python 인증 설정 모듈, `mobius_client.py`, Mobius 리소스·구독 및 음악 파일을 별도로 준비해야 합니다. AI 노트북의 모델 ID와 로딩 클래스가 일치하지 않으며, 에어컨 OFF용 IR 데이터도 실제 장치 신호로 교체해야 합니다.
