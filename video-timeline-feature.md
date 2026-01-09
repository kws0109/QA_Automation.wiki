# 비디오 타임라인 마커 기능

## 개요

병렬 실행 리포트의 비디오 플레이어에 스텝별 마커를 표시하여 테스트 실행 과정을 시각적으로 파악할 수 있는 기능

---

## 구현 내용

### 1. 비디오 타임라인 UI

**파일**: `frontend/src/components/ParallelReports/ParallelReports.tsx`

- 비디오 플레이어 아래에 타임라인 바 추가
- 현재 재생 위치를 나타내는 진행 바
- 각 스텝 위치에 컬러 마커 표시

### 2. 마커 색상 규칙

| 상태 | 색상 | 의미 |
|------|------|------|
| passed | 녹색 (#a6e3a1) | 성공한 스텝 |
| failed | 빨간색 (#f38ba8) | 실패한 스텝 |
| waiting | 노란색 (#f9e2af) | 대기 중인 스텝 |

### 3. 마커 인터랙션

- **클릭**: 해당 시점으로 비디오 이동
- **호버**: 툴팁 표시 (노드ID, 액션명, 상태)

### 4. 대기 액션 이중 마커

대기 액션 실행 시 두 개의 마커를 기록:

1. **대기 시작**: `status: 'waiting'` (노란색)
2. **대기 완료**: `status: 'passed'` 또는 `'failed'` (녹색/빨간색)

**적용 액션**:
- `wait`
- `waitUntilGone`
- `waitUntilExists`
- `waitUntilTextGone`
- `waitUntilTextExists`
- `waitUntilImage`
- `waitUntilImageGone`

---

## 스크린샷 캡처 정책

### 캡처되는 스크린샷 타입

| 타입 | 상황 | 비디오 녹화 시 |
|------|------|---------------|
| `highlight` | 이미지 인식 성공 (tapImage, waitUntilImage) | 캡처 O |
| `failed` | 타임아웃 실패 | 캡처 O |
| `final` | 시나리오 정상 완료 | 캡처 X (비디오로 대체) |

### 설계 결정

1. **`error` 타입 제거**: 예외적 에러(드라이버 끊김, 앱 크래시 등) 발생 시 스크린샷 캡처가 불가능한 경우가 대부분이므로 제거

2. **비디오 녹화 시 final 스크린샷 생략**: 비디오에서 최종 화면을 확인할 수 있으므로 중복 캡처 불필요

3. **타임아웃 실패 구분**: 이미지 타임아웃 등 예상된 실패는 `failed`, 예외적 에러는 step 상태로만 기록

---

## 기술적 세부사항

### 스텝 위치 계산

```typescript
const getStepPosition = (step, videoStartTime, videoDuration) => {
  const stepTime = new Date(step.startTime).getTime();
  const videoStart = new Date(videoStartTime).getTime();
  const offsetMs = stepTime - videoStart;
  return (offsetMs / videoDuration) * 100;
};
```

### 타임아웃 에러 처리

이미지 타임아웃 등 예상된 실패는 `failed`로 처리:

```typescript
const isTimeout = error.message.includes('타임아웃') || error.message.includes('timeout');
stepStatus = isTimeout ? 'failed' : 'error';
```

### 스크린샷 정보 UI 개선

스크린샷 정보 표시 시 줄바꿈 방지 및 액션명 표시:

```css
.screenshot-info {
  flex-wrap: nowrap;
}
.screenshot-node {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
```

---

## 파일 변경 목록

| 파일 | 변경 내용 |
|------|----------|
| `backend/src/services/parallelExecutor.ts` | 대기 액션 이중 마커, 타임아웃 처리, error 스크린샷 제거 |
| `backend/src/services/parallelReport.ts` | captureScreenshot 타입에서 error 제거 |
| `backend/src/types/index.ts` | ScreenshotInfo.type에서 error 제거 |
| `frontend/src/components/ParallelReports/ParallelReports.tsx` | 타임라인 UI, 스크린샷 액션명 표시 |
| `frontend/src/components/ParallelReports/ParallelReports.css` | 타임라인, 마커, 스크린샷 정보 스타일 |
| `frontend/src/types/index.ts` | ScreenshotInfo.type에서 error 제거 |

---

## 사용 예시

1. 디바이스 관리 탭에서 병렬 실행
2. 실행 리포트 탭에서 리포트 선택
3. 디바이스 탭 클릭 후 비디오 섹션 확인
4. 타임라인 마커 클릭으로 특정 스텝 시점 확인

---

## 향후 개선 가능 사항

- 마커 간격이 좁을 때 그룹화 표시
- 마커 필터링 (성공만, 실패만 표시)
- 스텝 목록과 마커 연동 (목록 클릭 시 마커 하이라이트)
