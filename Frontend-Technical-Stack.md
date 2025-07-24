<h1>언어</h1>
<h2>Typescript</h2>
<h1>라이브러리</h1>
<h2>React</h2>
<h1>번들러</h1>
<h2>webpack</h2>
<h1>스타일</h1>
<h2>emotion</h2>
<h2><strong>🎨 스타일 라이브러리 선택 배경: 왜 Emotion인가?</strong></h2>
<p>우리 팀은 스타일링 도구로 CSS Modules와 Emotion을 비교 분석한 결과, <strong>Emotion</strong>을 선택하기로 결정했다. 그 결정의 근거는 다음과 같다:</p>
<hr>
<h3><strong>✅ 개발 편의성과 DX(Developer Experience)</strong></h3>
<ul>
<li>CSS Module의 경우 매번 className을 수동으로 지정해야 하는 번거로움이 존재하며, 컴포넌트 기반 스타일 작성 시 가독성과 유지보수가 어렵다.</li>
<li>Emotion은 <strong>JS/TS 문맥 안에서 자연스럽게 스타일을 정의</strong>할 수 있고, props 기반 조건부 스타일링도 간결하게 표현 가능하다.</li>
<li>프로젝트를 진행하면서 스타일 변경이나 조건부 분기 로직이 많을 것으로 예상되기 때문에, 더 나은 DX를 제공하는 Emotion이 적합하다고 판단했다.</li>
</ul>
<hr>
<h3><strong>🔄 동적 스타일링 지원</strong></h3>
<ul>
<li>구현하려는 서비스 특성상 <strong>사용자 인터랙션과 상태 변화에 따른 스타일 변경이 빈번</strong>하다.</li>
<li>Emotion은 props 기반 스타일, 상태 기반 동적 스타일링에 매우 유리하며, 조건부 스타일을 선언형으로 작성할 수 있다.</li>
<li>이 점은 유연하고 반응적인 UI를 구현하는 데 필수적이다.</li>
</ul>
<hr>
<h3><strong>🚀 성능적 고려사항</strong></h3>
<ul>
<li>CSS Module이 초기 렌더링 시 정적 스타일로 인해 약간 더 빠를 수 있으나, 현재 프로젝트는 빌드 용량이나 렌더링 성능에서 <strong>Emotion이 병목을 만들 만큼 대규모가 아니다</strong>.</li>
<li>Emotion의 런타임 비용이 실제 퍼포먼스 병목으로 작용할 가능성은 낮다고 판단했다.</li>
</ul>
<hr>
<h3><strong>📦 빌드 용량</strong></h3>
<ul>
<li>서비스 규모나 사용 범위를 고려했을 때, Emotion 사용이 <strong>빌드 용량에 유의미한 부담을 주지 않는다.</strong></li>
<li>특히 Emotion은 사용하지 않는 스타일은 빌드 결과물에 포함되지 않도록 최적화 가능 (babel-plugin, linaria와 유사한 static extraction도 옵션 제공).</li>
</ul>
<hr>
<h3><strong>🧠 최종 결론</strong></h3>
<blockquote>
<p>우리 팀은 <strong>동적 스타일링 개발 생산성 유지보수 효율성 성능 이슈의 무의미함</strong></p>
</blockquote>
<hr>
<h2><strong>🔁 Emotion 선택 이유 한눈에 보기</strong></h2>

항목 | Emotion의 장점 요약
-- | --
개발자 경험 (DX) | class 없이 직관적인 스타일 작성 가능, 재사용성과 선언적 조건부 스타일
동적 스타일링 | props 기반 조건부 스타일 지원, 사용자 상태 반영이 쉬움
성능 | 현 스케일에서는 문제 없음, 런타임 부담 크지 않음
빌드 용량 | 큰 차이 없음, 최적화 가능
유지보수 관점 | 컴포넌트 기반 스타일링 구조가 코드 분리/리팩토링에 유리


<h1>상태관리 (옵션)</h1>
<p>1차 데모에서 확정할 필요성을 느끼지 못함</p>
<h1>테스트 </h1>
<p>MSW → 3차 데모 때 적용예정</p>
<ul>
<li>구현 단계에서 명세서 나오고 테스트</li>
<li>API 연동 단계에서 테스트 필요</li>
</ul>
<p>vitest → 3차 데모 때 적용예정</p>
<ul>
<li>하나의 기능 단위로 테스트 → 하나의 함수</li>
<li>TDD까지는 아니지만, 함수를 만들면서 테스트 작성 → 테스트 누락 예방</li>
</ul>
<p>RTL → 통합 &amp; E2E -> 3차 데모 이후에 적용 예정</p>
<ul>
<li>하나의 기능을 사용자가 사용하는 시나리오대로 테스트</li>
<li>E2E 테스트 처음부터 끝까지 사용자 사용 플로우 테스트</li>
</ul>
<p>StoryBook -> 3차 데모 때 적용예정</p>
<ul>
<li>서비스가 반응형이라 스토리북으로 테스트하기 적절</li>
<li>컴포넌트를 구현하면서 스토리북 작성</li>
</ul>
<!-- notionvc: 075c7806-257e-4143-ba7c-2f64cc52d66c -->