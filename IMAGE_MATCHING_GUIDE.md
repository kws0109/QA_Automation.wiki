<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>이미지 인식 & OCR 코드 가이드</title>
    <style>
        @import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');

        :root {
            --primary-color: #2563eb;
            --text-color: #333333;
            --bg-color: #ffffff;
            --code-bg: #f6f8fa;
            --border-color: #e5e7eb;
        }

        body {
            font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, system-ui, Roboto, sans-serif;
            line-height: 1.6;
            color: var(--text-color);
            max-width: 210mm; /* A4 width */
            margin: 0 auto;
            padding: 40px;
            background-color: var(--bg-color);
        }

        /* Typography */
        h1 {
            font-size: 2.5rem;
            border-bottom: 3px solid var(--primary-color);
            padding-bottom: 15px;
            margin-bottom: 30px;
            color: #111;
        }

        h2 {
            font-size: 1.8rem;
            margin-top: 50px;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 1px solid var(--border-color);
            color: #1f2937;
            page-break-after: avoid;
        }

        h3 {
            font-size: 1.4rem;
            margin-top: 35px;
            margin-bottom: 15px;
            color: #374151;
            page-break-after: avoid;
        }

        p { margin-bottom: 1rem; text-align: justify; }

        /* Blockquotes */
        blockquote {
            background-color: #f3f4f6;
            border-left: 5px solid var(--primary-color);
            margin: 20px 0;
            padding: 15px 20px;
            border-radius: 4px;
        }

        /* Code Blocks */
        pre {
            background-color: var(--code-bg);
            border: 1px solid var(--border-color);
            border-radius: 6px;
            padding: 15px;
            overflow-x: auto;
            font-family: 'Consolas', 'Monaco', 'Menlo', 'Courier New', monospace; /* 폰트 강화 */
            font-size: 0.85rem;
            margin: 20px 0;
            page-break-inside: avoid;
            tab-size: 4;
        }
        
        code {
            font-family: 'Consolas', 'Monaco', 'Menlo', 'Courier New', monospace;
        }

        /* ASCII Art Styling - 수정된 부분 */
        .ascii-art {
            display: block;
            font-family: 'Consolas', 'Monaco', 'Menlo', 'Courier New', monospace !important; /* 고정폭 강제 */
            white-space: pre; /* 공백 유지 */
            word-wrap: normal; /* 줄바꿈 방지 */
            overflow-x: auto; /* 넘치면 스크롤 */
            background-color: #fff;
            border: 1px dashed #cbd5e1;
            padding: 15px;
            margin: 15px 0;
            font-size: 12px; /* 고정 픽셀 크기 사용 */
            line-height: 1.3; /* 줄 간격 조정 */
            color: #444;
            
            /* 정렬 깨짐 방지 핵심 속성 */
            letter-spacing: 0px; 
            font-variant-ligatures: none;
            -webkit-font-smoothing: antialiased;
            page-break-inside: avoid;
        }

        /* Tables */
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 25px 0;
            font-size: 0.95rem;
            page-break-inside: avoid;
        }

        th, td {
            border: 1px solid var(--border-color);
            padding: 12px;
            text-align: left;
        }

        th {
            background-color: #f9fafb;
            font-weight: 600;
        }

        /* TOC */
        .toc {
            background-color: #f8fafc;
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 40px;
        }
        .toc ul {
            list-style-type: none;
            padding-left: 0;
        }
        .toc li { margin-bottom: 8px; }
        .toc a {
            text-decoration: none;
            color: var(--primary-color);
            font-weight: 500;
        }
        .toc a:hover { text-decoration: underline; }

        /* Print Settings */
        @media print {
            body { 
                padding: 0; 
                max-width: 100%;
                -webkit-print-color-adjust: exact; /* 배경색 인쇄 강제 */
                print-color-adjust: exact;
            }
            h2 { page-break-before: always; }
            h2:first-of-type { page-break-before: auto; }
            a { text-decoration: none; color: #000; }
            .toc { display: none; }
            
            /* 인쇄 시 ASCII 아트 잘림 방지 */
            .ascii-art {
                border: 1px solid #ddd;
                white-space: pre-wrap; /* 필요시 줄바꿈 허용하되 가급적 유지 */
                font-size: 11px; /* 인쇄 시 폰트 약간 축소 */
                overflow: hidden;
            }
            pre {
                white-space: pre-wrap;
                word-break: break-all;
            }
        }
    </style>
</head>
<body>

    <header>
        <h1>이미지 인식 & OCR 코드 가이드</h1>
        <blockquote>
            <strong>목적:</strong> 이 가이드는 코드를 직접 작성할 수 있을 정도의 이해도를 갖추기 위한 학습 자료입니다.<br>
            단순한 API 문서가 아닌, <strong>"왜 이렇게 구현했는가"</strong>를 이해하는 데 초점을 맞춥니다.
        </blockquote>
    </header>

    <div class="toc">
        <h3>목차</h3>
        <ul>
            <li><a href="#part1">파트 1: 기초 개념</a></li>
            <li><a href="#part2">파트 2: 핵심 알고리즘</a></li>
            <li><a href="#part3">파트 3: 실제 문제와 해결책</a></li>
            <li><a href="#part4">파트 4: 핵심 코드 해설</a></li>
            <li><a href="#part5">파트 5: 아키텍처 결정</a></li>
            <li><a href="#appendix">부록: 파일 위치 참조</a></li>
        </ul>
    </div>

    <section id="part1">
        <h2>파트 1: 기초 개념</h2>

        <h3>1.1 이미지가 컴퓨터에서 어떻게 표현되는가?</h3>
        <p>이미지는 <strong>픽셀(pixel)</strong>의 2차원 배열입니다.</p>
        
        <img src="images/pixel-grid.svg" alt="픽셀 좌표계" style="max-width: 100%; height: auto; margin: 15px 0;">

        <p><strong>각 픽셀의 구성:</strong></p>
        <ul>
            <li><strong>컬러 이미지 (RGB):</strong> 각 픽셀 = (Red, Green, Blue) 3개 값, 각 0~255</li>
            <li><strong>그레이스케일:</strong> 각 픽셀 = 밝기 1개 값, 0(검정)~255(흰색)</li>
        </ul>

        <pre><code>// 1920x1080 컬러 이미지의 메모리 크기
// = 1920 × 1080 × 3(RGB) = 약 6.2MB

// 그레이스케일로 변환하면
// = 1920 × 1080 × 1 = 약 2MB (1/3로 감소)</code></pre>

        <p><strong>왜 그레이스케일을 사용하나?</strong></p>
        <ul>
            <li>연산량 1/3로 감소 (3채널 → 1채널)</li>
            <li>색상 변화에 영향 받지 않음 (버튼 색이 바뀌어도 형태로 인식)</li>
            <li>템플릿 매칭 정확도는 유지됨</li>
        </ul>

        <h3>1.2 템플릿 매칭이란?</h3>
        <p><strong>핵심 개념:</strong> 작은 이미지(템플릿)를 큰 이미지(스크린샷)에서 찾는 것</p>

        <img src="images/template-matching.svg" alt="템플릿 매칭 개념" style="max-width: 100%; height: auto; margin: 15px 0;">

        <p><strong>슬라이딩 윈도우 방식:</strong></p>
        <p>좌상단부터 시작하여 1픽셀씩 이동하며 비교, 가장 유사한 위치(N단계)를 찾아냅니다.</p>

        <h3>1.3 OCR이란?</h3>
        <p><strong>OCR (Optical Character Recognition):</strong> 이미지에서 텍스트를 인식하는 기술</p>

        <img src="images/ocr-process.svg" alt="OCR 처리 과정" style="max-width: 100%; height: auto; margin: 15px 0;">

        <p><strong>이 프로젝트에서 OCR을 사용하는 이유:</strong></p>
        <ul>
            <li>이미지 템플릿 없이 텍스트만으로 UI 요소 찾기</li>
            <li>동적으로 변하는 텍스트 (점수, 시간 등) 인식</li>
            <li>다국어 지원 용이</li>
        </ul>
    </section>

    <section id="part2">
        <h2>파트 2: 핵심 알고리즘</h2>

        <h3>2.1 템플릿 매칭 알고리즘 비교</h3>
        <p>OpenCV는 6가지 템플릿 매칭 알고리즘을 제공합니다:</p>

        <table>
            <thead>
                <tr>
                    <th>알고리즘</th>
                    <th>특징</th>
                    <th>결과 해석</th>
                    <th>조명 변화</th>
                </tr>
            </thead>
            <tbody>
                <tr><td><strong>TM_SQDIFF</strong></td><td>차이의 제곱합</td><td>0에 가까울수록 일치</td><td>❌ 민감</td></tr>
                <tr><td><strong>TM_SQDIFF_NORMED</strong></td><td>정규화된 차이</td><td>0에 가까울수록 일치</td><td>⚠️ 보통</td></tr>
                <tr><td><strong>TM_CCORR</strong></td><td>상관관계</td><td>높을수록 일치</td><td>❌ 민감</td></tr>
                <tr><td><strong>TM_CCORR_NORMED</strong></td><td>정규화된 상관관계</td><td>1에 가까울수록 일치</td><td>⚠️ 보통</td></tr>
                <tr><td><strong>TM_CCOEFF</strong></td><td>상관계수</td><td>높을수록 일치</td><td>✅ 강함</td></tr>
                <tr><td><strong>TM_CCOEFF_NORMED</strong></td><td>정규화된 상관계수</td><td>1에 가까울수록 일치</td><td>✅ 강함</td></tr>
            </tbody>
        </table>

        <p><strong>왜 TM_CCOEFF_NORMED를 선택했는가?</strong></p>
        <ol>
            <li><strong>조명 변화에 강함:</strong> 게임 화면의 낮/밤 변화나 평균 밝기 차이를 보정합니다.</li>
            <li><strong>결과 해석이 직관적:</strong> -1 ~ 1 범위로, 0.9면 90% 일치라고 직관적으로 이해 가능합니다.</li>
            <li><strong>속도와 정확도의 균형:</strong> 실시간 게임 테스트에 적합한 성능을 제공합니다.</li>
        </ol>

        <h3>2.2 Confidence(신뢰도)와 Threshold(임계값)</h3>
        <pre><code>// OpenCV TM_CCOEFF_NORMED 결과: -1 ~ 1
// 우리 코드에서 0 ~ 1로 정규화: (원본값 + 1) / 2

const maxVal = 0.8;  // OpenCV 원본 결과
const confidence = (maxVal + 1) / 2;  // = 0.9 (90%)</code></pre>

        <p><strong>Threshold 설정 가이드:</strong></p>
        <ul>
            <li><strong>UI 버튼 (0.85~0.90):</strong> 디자인 일관성이 높음</li>
            <li><strong>게임 캐릭터 (0.75~0.85):</strong> 애니메이션으로 변형이 있음</li>
            <li><strong>아이콘 (0.90~0.95):</strong> 작고 명확한 이미지</li>
        </ul>

        <h3>2.4 OCR 토큰 결합 매칭</h3>
        <p><strong>문제 상황:</strong> OCR 엔진은 "게임시작"을 "게임", "시작"으로 쪼개서 인식하여 검색에 실패하는 경우가 있습니다.</p>
        <p><strong>해결책: 2단계 검색</strong></p>
        <ol>
            <li>개별 토큰에서 직접 검색</li>
            <li>실패 시, Y좌표가 비슷(높이의 50% 이내 차이)한 인접 토큰들을 결합하여 재검색</li>
        </ol>
    </section>

    <section id="part3">
        <h2>파트 3: 실제 문제와 해결책</h2>

        <h3>3.1 멀티스케일 매칭: 화면 크기가 다르면?</h3>
        <p><strong>문제:</strong> 템플릿 제작 환경(1080p)과 테스트 디바이스 해상도(QHD, 720p 등)가 다르면 매칭에 실패합니다.</p>
        <p><strong>해결책:</strong> 0.7x ~ 1.3x 범위에서 스케일을 조정하며 매칭을 시도합니다. 성능 최적화를 위해 원본 크기(1.0x)에 가까운 순서로 시도하고, 임계값을 넘으면 조기 종료합니다.</p>

        <h3>3.2 ROI (Region of Interest): 검색 속도 최적화</h3>
        <p><strong>문제:</strong> 전체 화면(1920×1080) 검색 시 연산량이 과다합니다 (약 187만 회 비교).</p>
        <p><strong>해결책:</strong> 검색 영역을 제한(ROI)하여 매칭 횟수를 약 10만 회로 90% 감소시킵니다. 해상도 독립적인 상대 좌표(0~1 비율)를 사용하는 것이 좋습니다.</p>

        <h3>3.3 OCR 캐시: 동일 화면 재검색 최적화</h3>
        <p><strong>전략:</strong> 5초 TTL 캐시를 적용합니다. 동일 화면에서 "로그인", "아이디", "비밀번호" 등을 순차적으로 검색할 때, API를 중복 호출하지 않고 캐시된 결과를 사용하여 비용과 시간을 절약합니다.</p>
    </section>

    <section id="part4">
        <h2>파트 4: 핵심 코드 해설</h2>

        <h3>4.1 이미지 매칭 핵심 코드 (imageMatch.ts)</h3>
        <p>OpenCV를 사용한 템플릿 매칭의 실제 구현부입니다.</p>

        <pre><code>private async matchTemplateOpenCV(
  screenshotBuffer: Buffer,
  templateBuffer: Buffer,
  threshold: number,
  region?: { x, y, width, height }
): Promise&lt;MatchResult&gt; {

  // 1. 이미지 디코딩 및 그레이스케일 변환
  const srcMat = cv.imdecode(screenshotBuffer).cvtColor(cv.COLOR_BGR2GRAY);
  const tmplMat = cv.imdecode(templateBuffer).cvtColor(cv.COLOR_BGR2GRAY);

  // 2. 템플릿 매칭 (정규화된 상관계수 사용)
  const resultMat = srcGray.matchTemplate(tmplMat, cv.TM_CCOEFF_NORMED);

  // 3. 최대값(최적 매칭 위치) 찾기
  const minMax = resultMat.minMaxLoc();
  const maxVal = minMax.maxVal;
  const maxLoc = minMax.maxLoc;

  // 4. 결과 정규화 (-1~1 -> 0~1)
  const confidence = (maxVal + 1) / 2;
  const found = confidence >= threshold;

  return {
    found,
    x: region ? region.x + maxLoc.x : maxLoc.x,
    y: region ? region.y + maxLoc.y : maxLoc.y,
    width: tmplMat.cols,
    height: tmplMat.rows,
    confidence,
  };
}</code></pre>

        <h3>4.2 OCR 토큰 결합 매칭 (textMatcher.ts)</h3>
        <p>쪼개진 텍스트를 같은 줄 기준으로 결합하여 검색하는 로직입니다.</p>
        <pre><code>private findInCombinedTokens(texts: DetectedText[], searchText: string): DetectedText[] {
  // 1. Y좌표 기준으로 같은 줄 그룹화 (오차 허용: 높이의 50%)
  // 2. 각 줄 내에서 X좌표 정렬
  // 3. 슬라이딩 윈도우로 토큰 결합 (2~5개)
  
  for (const line of lines) {
    for (let windowSize = 2; windowSize <= 5; windowSize++) {
        // 윈도우 내 토큰 결합 및 검색어 비교
        const combinedText = windowTokens.map(t => t.text).join('');
        
        if (combinedText.includes(searchText)) {
            // 결합된 바운딩 박스 계산하여 반환
        }
    }
  }
}</code></pre>
    </section>

    <section id="part5">
        <h2>파트 5: 아키텍처 결정</h2>
        
        <h3>5.1 백엔드 중앙 집중식 매칭</h3>
        <img src="images/architecture.svg" alt="시스템 아키텍처" style="max-width: 100%; height: auto; margin: 15px 0;">
        <p><strong>장점:</strong> 템플릿 일괄 관리 용이, 디바이스 연산 부담 제거, 라이브러리 버전 관리 용이.</p>

        <h3>5.2 Google Vision vs PaddleOCR</h3>
        <table>
            <thead>
                <tr>
                    <th>항목</th>
                    <th>Google Vision</th>
                    <th>PaddleOCR</th>
                </tr>
            </thead>
            <tbody>
                <tr><td><strong>정확도(한국어)</strong></td><td>★★★★★</td><td>★★★☆☆</td></tr>
                <tr><td><strong>비용/환경</strong></td><td>유료 (API) / 프로덕션</td><td>무료 (자체 서버) / 개발</td></tr>
            </tbody>
        </table>
        <p>상황에 따라 엔진을 교체할 수 있도록 설계되었습니다.</p>
    </section>

    <section id="appendix">
        <h2>부록: 파일 위치 참조</h2>
        <table>
            <thead>
                <tr>
                    <th>파일</th>
                    <th>경로</th>
                    <th>핵심 내용</th>
                </tr>
            </thead>
            <tbody>
                <tr><td>이미지 매칭 서비스</td><td>backend/src/services/imageMatch.ts</td><td>OpenCV 템플릿 매칭</td></tr>
                <tr><td>텍스트 매칭 서비스</td><td>backend/src/services/textMatcher/textMatcher.ts</td><td>OCR + 토큰 매칭</td></tr>
                <tr><td>이미지 타입</td><td>backend/src/types/image.ts</td><td>MatchResult, Options 등</td></tr>
            </tbody>
        </table>
    </section>

    <footer style="margin-top: 50px; text-align: center; color: #888; font-size: 0.8rem; border-top: 1px solid #eee; padding-top: 20px;">
        <p>최종 수정일: 2026-01-31</p>
    </footer>

</body>
</html>