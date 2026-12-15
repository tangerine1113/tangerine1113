# 한규리 | 프로젝트 포트폴리오

전자공학을 전공하고, 센서·모터 제어와 보드 간 통신을 구현했습니다. Jetson·STM32·FPGA를 활용해 장비 동작을 제어하고, 실측 파형과 시연으로 동작을 검증한 프로젝트를 정리했습니다.

## 프로젝트

| 프로젝트 | 구현 내용 | 코드·시연 |
| --- | --- | --- |
| **반도체 OHT·Load Port 연동** | Jetson 중앙 FSM과 STM32를 연결해 FOUP 반송을 구현하고, SEMI E84를 참고한 유선 PIO 인계 시퀀스를 구성했습니다. | [코드·설계](https://github.com/takecareYata/oht_project) · [시연](https://github.com/takecareYata/oht_project#시연-영상) |
| **스마트 가스 모니터링** | STM32·Qt·Android를 연동해 센서 값과 현장 영상을 모니터링하고, 위험 조건에서 밸브·환기 팬·경보를 제어하는 프로토타입을 제작했습니다. | [코드·시연](https://github.com/hckim-dev/smart-monitoring-system) |
| **Basys3 I²C 센서 모니터링** | Verilog로 Basys3 두 대 간 I²C 통신을 구현했습니다. Slave가 측정한 거리·온도·습도를 Master가 읽어 OLED와 LED에 표시합니다. | [코드·FSM](https://github.com/tangerine1113/basys3-i2c-sensor-monitor) · [시연](https://github.com/tangerine1113/basys3-i2c-sensor-monitor#시연-영상) |
| **Smart Fan Linux 디바이스 드라이버** | Jetson에서 GPIO·IRQ로 센서 입력을 읽고 PWM으로 팬을 제어했습니다. 문자 디바이스로 커널 드라이버와 사용자 프로그램을 연결했습니다. | [코드·시연 자료](https://github.com/sunhokim1/Linux-Driver-Team-Project---AI-System-on-Chip-Developer) |
| **ATmega128A 초음파 장애물 회피 자동차** | UART 수동 조종과 초음파 자동 회피 모드를 구현했습니다. 전방 거리 20 cm를 기준으로 전진 또는 좌회전합니다. | [코드·제어 흐름](https://github.com/tangerine1113/avr-obstacle-avoidance-car) · [시연](https://github.com/tangerine1113/avr-obstacle-avoidance-car#시연-영상) |
| **ATmega128 비접촉 온도 감지 자동문** | MLX90614와 TWI로 통신해 측정값을 LCD에 표시하고, 조건에 따라 서보를 구동했습니다. | [보고서 소스·동작 도식](https://github.com/tangerine1113/atmega128-temperature-door) |
| **Basys3 전자레인지 제어 모형** | READY·COOK·PAUSED·DONE 상태를 Verilog FSM으로 구현하고 로터리 엔코더, FND, 서보와 연동했습니다. | [코드·FSM](https://github.com/tangerine1113/basys3-microwave-controller) |
| **DC 모터 제어 시스템** | 인터럽트와 FSM을 활용해 DC 모터를 제어하는 팀 프로젝트입니다. | [코드·설계](https://github.com/qkrtkdgus010208/ARM-Motor_Controller_System) |
| **BreadVision AI 빵 인식 POS** | YOLO 모델로 빵 종류를 인식하고 계산 화면에 반영했습니다. ONNX 변환과 TensorRT를 거쳐 Jetson에 배포했습니다. | [팀 프로젝트](https://github.com/Kyuhyeon34/AI_POS_System) · [Jetson 버전](https://github.com/boyfromdouble00/BreadVision) |

## 추가 프로젝트 경험

| 프로젝트 | 구현 내용 |
| --- | --- |
| **스마트 야외 주차장** | Raspberry Pi 5와 IR 센서 30개로 주차면 점유를 수집했습니다. 오실로스코프로 신호를 확인하고 전원·GND 배선과 센서 배치를 조정했습니다. |
| **Basys3 스톱워치·분초 시계** | Verilog로 시간 카운터와 상태 전이 로직을 설계하고 테스트벤치에서 동작을 확인했습니다. |

## 기타 코드

- [C 프로그래밍 저장소](https://github.com/tangerine1113/C-p)
