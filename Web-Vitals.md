## 글의 목적
Web Vitals 이해하기!

#### 참고자료
- https://web.dev/vitals/

## Web Vitals은 무엇인가?
웹 사이트가 좋은 UX를 제공하기 위해 필수적으로 지켜야 하는 Google에서 가이드하는 성능 품질 지표다.

### Web Vitals에서 어떤 성능 품질 지표를 가이드 할까?
로딩 성능 측정, 상호작용 측정, 시각적 안정성 측정한다.

#### 로딩 성능 측정은 구체적으로 어떤 항목을 측정할까?
- Time to First Byte (TTFB)
- First Contentful Paint (FCP)
- Largest Contentful Paint (LCP)

#### 로딩 성능에 따라 사용자에게 어떤 영향을 미칠까?
페이지 로그가 빠르게 될 수록 좋은 UX를 제공할 수 있음.

#### 상호작용 측정은 구체적으로 어떤 항목을 측정할까?
- Total Blocking Time (TBT)
- Time to Interactive (TTI)
- First Input Delay (FID)

#### 상호작용에 따라 사용자에게 어떤 영향을 미칠까?
상호작용이 빠를 수록 사용자에게 좋은 UX를 제공할 수 있다.

#### 시각정 안정성 측정은 구체적으로 어떤 항목을 측정할까?
- Cumulative Layout Shift (CLS)

#### 시각적 안정성에 따라 사용자에게 어떤 영향을 미칠까?
시각적 안정성이 높을 수록 좋은 UX를 제공할 수 있다.