> https://www.typescriptlang.org/docs/handbook/declaration-files/templates.html

#### JS 파일의 IDE 타입 추론 확인
- 목적: 작성된 JS를 유지한 상태에서 TS 작성으로 타입 추론 사용
- 확인한 내용
  - `XX.d.ts` 파일 작성시, IDE에서 JS의 타입 추적확인: 미동작
  - `@types/XX.d.ts` 파일 작성시, IDE에서 JS의 타입 추적확인: 미동작
- 결론: TS로 모두 마이그레이션 필요할 듯