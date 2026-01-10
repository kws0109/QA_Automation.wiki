# 디바이스 정보 영구 저장 및 실시간 모니터링

## 개요

한번 연결된 디바이스 정보를 JSON 파일로 저장하여 오프라인 상태에서도 목록에 표시되도록 하고, 연결된 디바이스의 실시간 상태(배터리, CPU 온도, 메모리, 스토리지)를 모니터링하는 기능을 구현했습니다.

## 배경

기존에는 ADB에 연결된 디바이스만 목록에 표시되어, 연결 해제 시 디바이스가 목록에서 사라지는 문제가 있었습니다. QA 담당자가 여러 디바이스를 관리할 때 이전에 테스트했던 디바이스 정보를 확인하기 어려웠습니다.

## 구현 내용

### 1. 디바이스 정보 영구 저장

**DeviceStorageService** (`backend/src/services/deviceStorage.ts`)
- 저장 경로: `backend/devices/{deviceId}.json`
- 저장 정보: 브랜드, 모델, Android 버전, SDK, 해상도, CPU ABI, 별칭
- 메서드:
  - `saveDevice()` - 디바이스 정보 저장/업데이트
  - `getAll()` - 모든 저장된 디바이스 조회
  - `getById()` - 특정 디바이스 조회
  - `updateAlias()` - 별칭 수정
  - `delete()` - 디바이스 삭제

### 2. 디바이스 목록 병합

**DeviceManager.getMergedDeviceList()**
1. ADB로 현재 연결된 디바이스 스캔
2. 저장된 디바이스 정보 로드
3. 연결된 디바이스: 실시간 정보 + 저장된 alias
4. 오프라인 디바이스: 저장된 정보 + status='offline'
5. 정렬: 연결된 디바이스 먼저, 그 다음 마지막 연결 시간순

### 3. 실시간 상태 모니터링

| 항목 | ADB 명령 | 단위 변환 |
|------|----------|-----------|
| 배터리 레벨 | `dumpsys battery` → level | % |
| 배터리 상태 | `dumpsys battery` → status | 코드 → 문자열 |
| 배터리 온도 | `dumpsys battery` → temperature | ÷10 → °C |
| CPU 온도 | `/sys/class/thermal/thermal_zone*/temp` | ÷1000 → °C |
| 메모리 | `/proc/meminfo` | KB → MB |
| 스토리지 | `df -h /data` | 자동 파싱 → GB |

### 4. API 추가

| 엔드포인트 | 메서드 | 설명 |
|-----------|--------|------|
| `/api/device/:id/alias` | PUT | 별칭 수정 |
| `/api/device/:id` | DELETE | 저장된 디바이스 삭제 |
| `/api/device/list/detailed` | GET | 병합된 목록 조회 (수정) |

### 5. Frontend UI 개선

**디바이스 카드**
- 디바이스명 클릭 시 인라인 별칭 편집 (Enter 저장, Esc 취소)
- 연결됨: 배터리/메모리/스토리지 바 표시
- 오프라인: "마지막 연결" 시간 표시, 삭제 버튼

**온도 표시**
- 배터리 온도: 40°C 이상 시 빨간색
- CPU 온도: 50°C 이상 시 빨간색

## 파일 변경 내역

### 신규
- `backend/src/services/deviceStorage.ts` - 디바이스 저장 서비스

### 수정
- `backend/src/services/deviceManager.ts` - 병합 로직, 온도 조회 추가
- `backend/src/routes/device.ts` - alias, delete API 추가
- `backend/src/types/index.ts` - SavedDevice 타입
- `frontend/src/types/index.ts` - cpuTemperature, batteryTemperature 추가
- `frontend/src/components/DeviceDashboard/` - UI 개선
- `frontend/src/App.tsx` - 불필요한 prop 제거
- `.gitignore` - `backend/devices/` 추가

## 데이터 흐름

```
┌─────────────────────────────────────────────────────────────┐
│ 디바이스 연결 시                                              │
├─────────────────────────────────────────────────────────────┤
│ 1. ADB 스캔으로 디바이스 발견                                 │
│ 2. DeviceStorageService.saveDevice() 호출                   │
│ 3. devices/{deviceId}.json 저장/업데이트                     │
│ 4. lastConnectedAt 갱신                                     │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ 디바이스 목록 조회 시 (10초 간격 폴링)                         │
├─────────────────────────────────────────────────────────────┤
│ 1. ADB 스캔 + 실시간 정보 수집 (병렬)                         │
│ 2. 저장된 디바이스 로드                                       │
│ 3. 병합: 연결됨 + 오프라인                                    │
│ 4. 정렬 후 반환                                              │
└─────────────────────────────────────────────────────────────┘
```

## 기술적 고려사항

### 로그 최적화
- 매 폴링마다 디바이스 저장 로그가 출력되는 문제
- `isNewDevice` 플래그로 새 디바이스일 때만 로그 출력

### 스토리지 조회 호환성
- `df -h` 실패 시 기본 `df` 명령으로 fallback
- 단위 자동 파싱 (G, M, K, 숫자)

### CPU 온도 조회
- thermal zone에서 `cpu`로 시작하는 첫 번째 항목 사용
- 에뮬레이터는 thermal zone이 없을 수 있음 (0 반환)

## 향후 개선 가능

1. **디바이스 그룹화**: 디바이스를 그룹으로 묶어서 관리
2. **알림 기능**: 배터리/온도 임계값 초과 시 알림
3. **히스토리**: 디바이스 상태 변화 기록 및 차트 표시
4. **원격 저장**: Cloudflare R2 등에 디바이스 정보 백업
