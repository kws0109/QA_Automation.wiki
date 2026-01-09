# 디바이스 대시보드 UI 개선

## 개요

디바이스 관리 탭의 실행 결과 및 로그 표시 UI를 개선하여 가독성 향상

---

## 변경 내용

### 1. 실행 섹션 너비 확대

```css
/* Before */
.execution-section {
  width: 400px;
}

/* After */
.execution-section {
  width: 480px;
  min-width: 480px;
}
```

### 2. 디바이스 표시 개선

기존: 디바이스 ID (`emulator-5554`)
변경: 브랜드 + 모델명 (`Samsung SM-G991B`)

```tsx
const device = devices.find(d => d.id === r.deviceId);
const deviceLabel = device ? `${device.brand} ${device.model}` : r.deviceId;
```

### 3. 에러 메시지 전체 표시

기존: 150px 제한, 말줄임 처리
변경: 전체 표시, 자동 줄바꿈

```css
.result-error {
  width: 100%;
  color: #e57373;
  font-size: 11px;
  word-break: break-word;
  line-height: 1.4;
}
```

### 4. 실행 로그 높이 확대

```css
.logs-list {
  max-height: 300px;  /* 200px → 300px */
}
```

### 5. 레거시 글로벌 스타일 제거

`App.css`에서 `.success`, `.error` 글로벌 클래스 제거
- 이 스타일이 컴포넌트별 스타일을 덮어씌우는 문제 해결

---

## 수정된 파일

| 파일 | 변경 내용 |
|------|----------|
| `frontend/src/App.css` | 레거시 .success/.error 스타일 제거 |
| `frontend/src/components/DeviceDashboard/DeviceDashboard.css` | 레이아웃 및 스타일 개선 |
| `frontend/src/components/DeviceDashboard/DeviceDashboard.tsx` | 디바이스 라벨 표시 로직 |

---

## 결과

- 에러 메시지 전체 확인 가능
- 디바이스 식별 용이 (브랜드/모델명)
- 로그 더 많이 한눈에 확인 가능
- CSS 충돌 문제 해결
