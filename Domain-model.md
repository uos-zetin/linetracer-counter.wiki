## 도메인 모델(Domain model)
### 다이어그램
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/f8bceed8-4800-4751-8971-6bbc26a634df">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/7f425690-373e-4103-8877-3654aab4cb2c">
  <img alt="domain model diagram" src="https://github.com/user-attachments/assets/7f425690-373e-4103-8877-3654aab4cb2c">
</picture>

- [light-image](https://github.com/user-attachments/assets/7f425690-373e-4103-8877-3654aab4cb2c)
- [dark-image](https://github.com/user-attachments/assets/f8bceed8-4800-4751-8971-6bbc26a634df)

### TypeScript 모델 예시 및 설명
```typescript
// 도메인 모델: 전국 라인 트레이서 로봇 경연 대회 계수기 시스템
// TypeScript 기반 interface/타입 정의 + 주석
// (2025.06 기준 설계 반영)

// --------------------------------------------------
// Participant: 경연자 정보
// --------------------------------------------------
export interface Participant {
  id: string; // 경연자 ID
  competitionId: string; // 소속 경연 ID (FK)
  name: string; // 경연자 이름
  affiliation: string; // 소속
  robotName: string; // 로봇 이름
  comment: string; // 하고 싶은 말
  orderRaw: number; // 원래 순번 (대회 신청 당시의 순번)
  order: number; // 현재 경연 순번
  givenTime: number; // 주어진 경연 시간 (단위: 초)
  status: "waiting" | "running" | "finished" | "withdrawn"; // 경연 상태
}

// --------------------------------------------------
// ManualRecord: 수동 계수자가 기록한 주행 시간 데이터
// --------------------------------------------------
export interface ManualRecord {
  id: string; // 수동 계수 기록 ID
  value: number; // 주행 시간 (단위: 초)
  recorderName: string; // 수동 계수자 이름
  recordedAt: Date; // 수동 계수 시각
  recordId: string | null; // 수동 계수값이 취합되어 반영된 Record ID (null이면 미반영)
}

// --------------------------------------------------
// Record: 최종 경연 기록 데이터
// --------------------------------------------------
export interface Record {
  id: string; // 경연 기록 ID
  participantId: string; // 경연자 ID (FK)
  value: number; // 주행 기록 (단위: 초)
  source: "stopwatch" | "manual"; // 기록 출처 (계수기/수동 계수)
  status: "pending" | "approved" | "rejected"; // 기록 승인 상태
  note: string; // 심판/관리자 비고란
  recordedAt: Date; // 기록 시각
}

// --------------------------------------------------
// Competition: 경연 단위 모델
// --------------------------------------------------
export interface Competition {
  id: string; // 경연 ID
  name: string; // 경연 이름
  description: string; // 경연 설명
  status: "ready" | "running" | "closed"; // 경연 상태
}

// --------------------------------------------------
// TimerLog: 타이머 시작 및 종료 시각 로그
// --------------------------------------------------
export interface TimerLog {
  id: string; // 타이머 ID
  participantId: string; // 경연자 ID (FK)
  startedAt: Date; // 타이머 시작 시각
  stoppedAt: Date | null; // 타이머 종료 시각 (null이면 진행 중)
}

// --------------------------------------------------
// Stopwatch: 계수기 스톱워치 모델
// --------------------------------------------------
export interface Stopwatch {
  id: string; // 등록된 스톱워치의 고유 ID
  name: string; // 스톱워치를 쉽게 식별할 수 있는 이름
  elapsedTime: number; // 스톱워치가 시작된 이후로 진행된 시간
  status: "started" | "stopped"; // 스톱워치 상태(시작/멈춤)
}


// --------------------------------------------------
// CounterSensorData: 계수기 하드웨어 센서 데이터 모델
// --------------------------------------------------
export interface CounterSensorData {
  timestamp: number; // Unix Timestamp (ms), 계수가 H/W 측 시각
  startSensor: number; // 출발 센서 값 (0~255)
  endSensor: number; // 도착 센서 값 (0~255)
}

// --------------------------------------------------
// 계수기 상태 머신 (개념 설명)
// --------------------------------------------------
/**
 * 계수기 상태 머신:
 * - IDLE: 초기화 및 대기 상태
 * - START: 출발 감지 후 주행 중 상태
 * - END_ENTRY: 도착 감지 시 상태
 * - END: 도착 상태가 k초 이상 유지되면 주행 종료 상태로 전이
 * - ERROR: 센서 이상 감지 시 진입 가능 (옵션)
 *
 * 상태 전이 이벤트:
 * - startSensor >= startThreshold: START 전이
 * - endSensor >= endThreshold: END_ENTRY 전이
 * - endSensor < endThreshold k초 유지: END 전이
 */
export type CounterState = "IDLE" | "START" | "END_ENTRY" | "END" | "ERROR";
```