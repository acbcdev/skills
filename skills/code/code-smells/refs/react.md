# React patterns

Search for where a good pattern should exist but does not. Report each as `<pattern> missing`, with the fix.

- **Custom hook**: component holds fetching, subscriptions, or `useState`+`useEffect` logic → `useX()`.
- **Composition**: component takes many props to toggle variants, or a `children`-shaped prop → compose via `children`/slots.
- **Compound components**: related parts share state through prop drilling or flags (Tabs, Select, Accordion) → parent + context + subcomponents.
- **Container/presentational split**: view cannot render without data fetching → pure view, data wired outside.
- **Context**: same prop drilled through 3+ levels → context or composition.
- **Reducer**: 3+ `useState` updated together, or state transitions as scattered setters → `useReducer`.
- **Derived state**: state copied from props/other state via `useEffect` → compute during render.
- **Lifted/colocated state**: state far from its only consumer, or shared by siblings without a common owner.
- **Memo/stable refs**: only where a measured re-render hurts; flag blanket `useMemo`/`useCallback` as KISS violations.
