# 이미지 인식 에러 메시지 개선

## 개요

이미지 인식 실패 시 에러 메시지에 템플릿 ID 대신 사용자가 지정한 템플릿 이름을 표시하도록 개선

---

## 문제점

기존 에러 메시지:
```
타임아웃: tpl_1767955227636 이미지가 30000ms 내에 나타나지 않음
```

사용자가 어떤 이미지인지 파악하기 어려움

---

## 해결

에러 메시지 개선:
```
타임아웃: 로그인버튼 이미지가 30000ms 내에 나타나지 않음
```

---

## 변경 내용

### `backend/src/appium/actions.ts`

각 이미지 관련 함수에서 `imageMatchService.getTemplate(templateId)`로 템플릿 정보를 조회하여 이름 사용:

```typescript
const template = imageMatchService.getTemplate(templateId);
const templateName = template?.name || templateId;  // fallback

// 에러 메시지
throw new Error(`타임아웃: ${templateName} 이미지가 ${timeout}ms 내에 나타나지 않음`);
```

### 수정된 함수

| 함수 | 용도 |
|------|------|
| `tapImage` | 이미지 탭 |
| `waitUntilImage` | 이미지 나타남 대기 |
| `waitUntilImageGone` | 이미지 사라짐 대기 |
| `imageExists` | 이미지 존재 확인 |

---

## 결과

- 에러 메시지 가독성 향상
- 리포트에서 실패 원인 파악 용이
- 템플릿 미존재 시 기존 ID를 fallback으로 사용하여 하위 호환성 유지
