# UI 레이아웃 개선 및 레거시 코드 제거

## 개요

Header 간소화 및 레거시 싱글톤 패턴 코드를 정리하여 UI 구조를 개선

---

## 변경 내용

### 1. Header 간소화

**Before**: 타이틀 + 서버 상태 + 시나리오 정보 + 버튼들 (새로만들기/불러오기/저장/실행)

**After**: 타이틀 + 서버 연결 상태만 표시

```tsx
// Header.tsx
function Header({ isSocketConnected }: HeaderProps) {
  return (
    <header className="header">
      <div className="header-left">
        <h1 className="header-title">Game Automation Tool</h1>
      </div>
      <div className="header-right">
        <div className="header-status">
          <span className={`status-dot ${isSocketConnected ? 'connected' : ''}`} />
          <span className="status-text">...</span>
        </div>
      </div>
    </header>
  );
}
```

### 2. 시나리오 툴바

시나리오 편집 탭 내부에 전용 툴바 추가:

```tsx
<div className="scenario-toolbar">
  <div className="scenario-info">
    <span className={`scenario-status ${saved ? 'saved' : 'unsaved'}`}>
      {saved ? '📄' : '📝'}
    </span>
    <span className="scenario-name">{name}</span>
  </div>
  <div className="scenario-actions">
    <button>✨ 새로 만들기</button>
    <button>📂 불러오기</button>
    <button>💾 저장</button>
  </div>
</div>
```

### 3. 레거시 코드 제거

| 컴포넌트 | 용도 | 대체 |
|----------|------|------|
| ReportModal | 싱글톤 실행 리포트 | ParallelReports 탭 |
| Console | 싱글톤 실행 로그 | DeviceDashboard 로그 |

**제거된 Socket.IO 이벤트:**
- `scenario:start`
- `scenario:node`
- `scenario:complete`
- `scenario:error`
- `scenario:stop`

---

## 파일 변경 목록

| 파일 | 변경 |
|------|------|
| `frontend/src/components/Header/Header.tsx` | props 간소화, JSX 축소 |
| `frontend/src/components/Header/Header.css` | 스타일 정리 |
| `frontend/src/App.tsx` | 시나리오 툴바 추가, 레거시 이벤트 제거 |
| `frontend/src/App.css` | 시나리오 툴바 스타일 추가 |
| `frontend/src/components/ReportModal/` | 삭제 |
| `frontend/src/components/Console/` | 삭제 |

---

## 결과

- Header 높이: 60px → 48px
- 코드 감소: -879줄, +124줄
- 시나리오 관련 UI가 해당 탭에만 표시되어 직관성 향상
