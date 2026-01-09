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
| error | 빨간색 (#f38ba8) | 에러 발생 스텝 |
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

이미지 타임아웃 등 예상된 실패는 `error`가 아닌 `failed`로 처리:

```typescript
const isTimeout = error.message.includes('타임아웃') || error.message.includes('timeout');
stepStatus = isTimeout ? 'failed' : 'error';
```

### CSS 특이성 문제 해결

전역 `.error` 클래스와 충돌 방지를 위해 특이성 강화:

```css
.video-timeline .timeline-marker.error {
  background: #f38ba8 !important;
  border: none !important;
  /* ... */
}
```

---

## 파일 변경 목록

| 파일 | 변경 내용 |
|------|----------|
| `backend/src/services/parallelExecutor.ts` | 대기 액션 이중 마커, 타임아웃 처리 |
| `backend/src/types/execution.ts` | ExecutionStatus에 'waiting' 추가 |
| `frontend/src/components/ParallelReports/ParallelReports.tsx` | 타임라인 UI, 마커 렌더링 |
| `frontend/src/components/ParallelReports/ParallelReports.css` | 타임라인, 마커, 툴팁 스타일 |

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
