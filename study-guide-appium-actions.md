# Appium 액션 모듈 학습 가이드

> QA 자동화 엔지니어 포트폴리오를 위한 핵심 코드 이해 자료

---

## 목차

1. [학습 목표](#1-학습-목표)
2. [파일 구조](#2-파일-구조)
3. [핵심 개념](#3-핵심-개념)
4. [코드 상세 분석](#4-코드-상세-분석)
5. [면접 예상 질문](#5-면접-예상-질문)
6. [다음 학습 모듈](#6-다음-학습-모듈)

---

## 1. 학습 목표

이 모듈을 학습하면 다음을 설명할 수 있어야 합니다:

- [ ] Appium이 모바일 디바이스를 어떻게 제어하는지
- [ ] 터치 동작(탭, 스와이프, 롱프레스)의 내부 원리
- [ ] 재시도(Retry) 패턴이 필요한 이유
- [ ] 게임 자동화에서 이미지 매칭이 필요한 이유

---

## 2. 파일 구조

```
backend/src/appium/actions/
├── index.ts      # Actions 메인 클래스 (모든 모듈 통합)
├── types.ts      # 타입 정의
├── utils.ts      # 공통 유틸리티 (ActionsBase, withRetry, buildSelector)
├── touch.ts      # ⭐ 터치 액션 (tap, swipe, longPress)
├── wait.ts       # 대기 액션 (waitUntilExists, waitUntilGone)
├── text.ts       # 텍스트/OCR 액션
├── image.ts      # ⭐ 이미지 매칭 액션
├── app.ts        # 앱 제어 (launch, terminate)
├── device.ts     # 디바이스 제어 (back, home)
└── element.ts    # 요소 확인 (elementExists)
```

**우선 학습 순서**: types.ts → utils.ts → touch.ts → image.ts

---

## 3. 핵심 개념

### 3.1 DriverProvider 패턴

```typescript
// 드라이버를 직접 저장하지 않고, "드라이버를 가져오는 함수"를 저장
type DriverProvider = () => Promise<Browser>;

// 사용 예시
class TouchActions {
  private driverProvider: DriverProvider;

  constructor(driverProvider: DriverProvider) {
    this.driverProvider = driverProvider;
  }

  async tap(x: number, y: number) {
    const driver = await this.driverProvider();  // 필요할 때 드라이버 획득
    // ...
  }
}
```

**왜 이렇게 할까?**
| 상황 | 직접 저장 시 문제 | DriverProvider 사용 시 |
|------|------------------|----------------------|
| 드라이버 아직 없음 | 에러 | 나중에 가져옴 |
| 세션 재연결 필요 | 옛날 드라이버 사용 | 항상 최신 드라이버 |
| 멀티 디바이스 | 어떤 드라이버인지 혼란 | 디바이스별 분리 |

---

### 3.2 터치 동작 원리

Appium은 **W3C WebDriver Actions API**를 사용합니다.

```typescript
// 터치 = "포인터"를 조작하는 것
await driver
  .action('pointer', { parameters: { pointerType: 'touch' } })
  .move({ x: 100, y: 200 })  // 손가락 위치 이동
  .down()                     // 손가락 누름 (터치 시작)
  .up()                       // 손가락 뗌 (터치 종료)
  .perform();                 // 실행
```

**각 액션별 동작 순서:**

| 액션 | 코드 시퀀스 | 실제 동작 |
|------|------------|----------|
| **탭** | move → down → up | 한 번 터치 |
| **롱프레스** | move → down → pause(1000ms) → up | 누르고 1초 유지 |
| **더블탭** | move → down → up → pause(50ms) → down → up | 빠르게 두 번 터치 |
| **스와이프** | move(시작) → down → pause(100ms) → move(끝, duration) → up | 드래그 |

**스와이프 상세:**
```typescript
async swipe(startX, startY, endX, endY, duration = 500) {
  await driver
    .action('pointer', { parameters: { pointerType: 'touch' } })
    .move({ x: startX, y: startY })           // 시작점으로 이동
    .down()                                    // 손가락 누름
    .pause(100)                                // 잠시 대기 (안정성)
    .move({ x: endX, y: endY, duration })     // 끝점으로 이동 (duration 동안)
    .up()                                      // 손가락 뗌
    .perform();
}
```

---

### 3.3 재시도 (Retry) 패턴

```typescript
async withRetry<T>(fn: () => Promise<T>, options): Promise<T> {
  const { retryCount = 3, retryDelay = 1000 } = options;

  for (let attempt = 1; attempt <= retryCount; attempt++) {
    try {
      return await fn();  // 성공하면 바로 반환
    } catch (error) {
      // 마지막 시도였으면 에러 던짐
      if (attempt === retryCount) throw error;

      // 재시도 불가능한 에러면 즉시 실패
      if (!shouldRetry(error)) throw error;

      console.log(`시도 ${attempt}/${retryCount} 실패, ${retryDelay}ms 후 재시도`);
      await delay(retryDelay);
    }
  }
}
```

**재시도가 필요한 상황:**
| 에러 | 원인 | 재시도 가능? |
|------|------|-------------|
| `no such element` | 요소가 아직 로딩 안됨 | ✅ 가능 |
| `stale element` | 요소가 변경됨 | ✅ 가능 |
| `timeout` | 일시적 네트워크 문제 | ✅ 가능 |
| `session deleted` | 앱 크래시 | ❌ 불가능 |
| `invalid session` | 세션 종료됨 | ❌ 불가능 |

---

### 3.4 셀렉터 전략

```typescript
function buildSelector(selector: string, strategy: SelectorStrategy): string {
  switch (strategy) {
    case 'id':
      // Android resource-id로 찾기
      return `android=new UiSelector().resourceId("${selector}")`;
    case 'text':
      // 화면에 보이는 텍스트로 찾기
      return `android=new UiSelector().text("${selector}")`;
    case 'xpath':
      // XML 경로로 찾기
      return selector;
    case 'accessibility id':
      // 접근성 ID로 찾기
      return `~${selector}`;
  }
}
```

**각 전략 비교:**
| 전략 | 예시 | 장점 | 단점 |
|------|------|------|------|
| id | `com.app:id/login_btn` | 빠름, 안정적 | 개발자가 ID 부여 필요 |
| text | `로그인` | 직관적 | 다국어 시 깨짐 |
| xpath | `//android.widget.Button[@text="로그인"]` | 유연함 | 느림, 취약함 |
| accessibility id | `login_button` | 표준화 | 잘 사용 안함 |

**🎮 게임에서의 문제:**
- 게임 UI는 Unity/Unreal 엔진으로 렌더링
- 네이티브 Android 요소가 아님 → **resource-id 없음**
- 해결책: **이미지 매칭** 또는 **OCR**

---

### 3.5 중지 메커니즘

```typescript
class ActionsBase {
  protected shouldStop: boolean = false;

  // 외부에서 중지 요청
  stop(): void {
    this.shouldStop = true;
  }

  // 모든 반복/대기에서 확인
  protected checkStop(): void {
    if (this.shouldStop) {
      throw new Error('사용자에 의해 중지됨');
    }
  }

  // 대기 시에도 중간중간 확인
  protected async delayMs(ms: number): Promise<void> {
    const interval = 100;  // 100ms마다 확인
    let waited = 0;

    while (waited < ms) {
      this.checkStop();  // 중지 요청 확인
      await new Promise(r => setTimeout(r, Math.min(interval, ms - waited)));
      waited += interval;
    }
  }
}
```

**왜 중요한가?**
- 30초 대기 중에도 즉시 중지 가능
- 50대 디바이스 동시 테스트 중 개별 중지 가능
- 무한 루프 방지

---

## 4. 코드 상세 분석

### 4.1 tap() 함수 전체 분석

```typescript
async tap(x: number, y: number, options: RetryOptions = {}): Promise<ActionResult> {
  // 1. 좌표 유효성 검증
  const tapX = Math.floor(x);  // 정수로 변환
  const tapY = Math.floor(y);

  if (!Number.isFinite(tapX) || !Number.isFinite(tapY)) {
    throw new Error(`잘못된 탭 좌표: x=${x}, y=${y}`);
  }

  if (tapX < 0 || tapY < 0) {
    throw new Error(`탭 좌표가 음수입니다: (${tapX}, ${tapY})`);
  }

  // 2. 재시도 래퍼로 감싸서 실행
  return this.withRetry(
    async () => {
      const driver = await this.getDriver();

      console.log(`[${this.deviceId}] 탭 실행: (${tapX}, ${tapY})`);

      try {
        // 3. 실제 탭 동작
        await driver
          .action('pointer', { parameters: { pointerType: 'touch' } })
          .move({ x: tapX, y: tapY })
          .down()
          .up()
          .perform();
      } catch (err) {
        // 4. 에러 시 화면 크기 확인 (디버깅용)
        const windowSize = await driver.getWindowRect();
        if (tapX > windowSize.width || tapY > windowSize.height) {
          throw new Error(`좌표가 화면 범위 벗어남`);
        }
        throw err;
      }

      return { success: true, action: 'tap', x: tapX, y: tapY };
    },
    {
      retryCount: options.retryCount || 2,
      retryDelay: options.retryDelay || 500,
      shouldRetry: (error) => isRetryableError(error),
    }
  );
}
```

**흐름 요약:**
1. 좌표 검증 (음수, NaN 방지)
2. withRetry로 감싸서 실패 시 재시도
3. WebDriver Actions API로 터치 실행
4. 실패 시 화면 크기와 비교하여 원인 파악

---

### 4.2 swipe() 함수 분석

```typescript
async swipe(
  startX: number,
  startY: number,
  endX: number,
  endY: number,
  duration: number = 500  // 기본 500ms
): Promise<ActionResult> {
  const driver = await this.getDriver();

  await driver
    .action('pointer', { parameters: { pointerType: 'touch' } })
    .move({ x: Math.round(startX), y: Math.round(startY) })  // 시작점
    .down()                                                    // 누름
    .pause(100)                                                // 안정화 대기
    .move({ x: Math.round(endX), y: Math.round(endY), duration })  // 이동
    .up()                                                      // 뗌
    .perform();

  return { success: true, action: 'swipe', startX, startY, endX, endY, duration };
}
```

**duration의 역할:**
- 짧으면 (100ms): 빠른 스와이프 (플릭)
- 길면 (1000ms): 느린 드래그
- 게임에서 스와이프 속도에 따라 다른 동작을 할 때 중요

---

## 5. 면접 예상 질문

### 기본 질문

| 질문 | 핵심 포인트 |
|------|------------|
| Appium이 모바일 기기를 어떻게 제어하나요? | WebDriver 프로토콜, UiAutomator2 드라이버 |
| tap()은 내부적으로 어떻게 동작하나요? | pointer action: move → down → up |
| 스와이프와 탭의 코드 차이점은? | pause + move with duration |
| 재시도 패턴이 필요한 이유는? | 일시적 실패 (로딩, 네트워크) 대응 |

### 심화 질문

| 질문 | 핵심 포인트 |
|------|------------|
| 게임 UI 자동화가 어려운 이유는? | 네이티브 요소 없음, resource-id 없음 |
| 이미지 매칭을 선택한 이유는? | 시각적으로 UI 인식, 게임에 적합 |
| 50대 디바이스를 어떻게 관리하나요? | 세션 풀, 디바이스별 Actions 인스턴스 |
| 테스트 중지를 어떻게 구현했나요? | shouldStop 플래그, 주기적 checkStop() |

### 답변 예시

**Q: 게임 UI 자동화가 어려운 이유는?**

> 게임은 Unity나 Unreal 같은 게임 엔진으로 UI를 렌더링합니다.
> 이 UI는 Android 네이티브 뷰가 아니라 OpenGL로 그려진 그래픽이기 때문에
> resource-id나 XPath로 요소를 찾을 수 없습니다.
>
> 그래서 이 프로젝트에서는 **이미지 템플릿 매칭**과 **OCR**을 사용했습니다.
> 화면을 캡처해서 찾고자 하는 이미지와 비교하여 위치를 찾고,
> 그 좌표로 탭을 수행하는 방식입니다.

---

## 6. 다음 학습 모듈

### 학습 순서

| 순서 | 모듈 | 파일 | 예상 시간 |
|------|------|------|----------|
| ✅ 1 | Appium 액션 | `actions/*.ts` | 완료 |
| 2 | 이미지 매칭 | `services/imageMatch.ts` | 1-2시간 |
| 3 | 테스트 실행 흐름 | `services/testExecutor.ts` | 2-3시간 |
| 4 | 세션 관리 | `services/sessionManager.ts` | 1시간 |

### 다음 시간 학습할 내용

**이미지 매칭 (`imageMatch.ts`)**
- OpenCV 템플릿 매칭 원리
- 유사도 임계값 설정
- ROI(관심 영역) 설정
- 하이라이트 이미지 생성

---

## 부록: 주요 타입 정의

```typescript
// 액션 결과
interface ActionResult {
  success: boolean;
  action?: string;
  [key: string]: unknown;
}

// 재시도 옵션
interface RetryOptions {
  retryCount?: number;   // 재시도 횟수 (기본: 3)
  retryDelay?: number;   // 재시도 간격 ms (기본: 1000)
  shouldRetry?: (error: Error) => boolean;  // 재시도 조건
}

// 셀렉터 전략
type SelectorStrategy = 'id' | 'xpath' | 'accessibility id' | 'text';

// 드라이버 제공자
type DriverProvider = () => Promise<Browser>;

// 대기 결과
interface WaitResult {
  success: boolean;
  action: string;
  waited?: number;      // 실제 대기 시간 ms
  tapped?: boolean;     // tapAfterWait 사용 시
}
```

---

*작성일: 2026-01-31*
*다음 학습: 이미지 매칭 모듈*
