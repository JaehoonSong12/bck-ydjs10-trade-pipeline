# Finite State Machines for UI Control Flow

Conflicting UI states are removed when template conditions are driven by one
**FSM** (**F**inite **S**tate **M**achine), which provides ***single-state
workflow control***. One active state controls both what appears on screen and
which buttons are enabled.

## Eliminating Boolean Explosion

**Boolean Explosion**, which means ***overlapping boolean flags***, occurs when
components track separate booleans such as `isLoading`, `isSubmitted`, and
`hasError`. Because `n` flags create `2^n` combos, broken states appear easily,
such as a loading spinner beside a fatal error banner.

- An FSM allows only one active state at a time, so only one legal screen state
  can exist.
- Under the **Golden Rule**, which enforces ***clean logic separation***, the
  FSM owns system state in TypeScript while the HTML template owns visual
  layout.
- Keeping state transitions out of templates and UI details (buttons, CSS
  classes, alert text) out of the FSM is *mandatory*.

## Structural Control Flow and Dynamic Property Binding

Modern Angular maps FSM states to templates through two built-in mechanisms,
replacing legacy `*ngIf` (structural directive) and `NgSwitch` (`[ngSwitch]`
attribute directive with `*ngSwitchCase` and `*ngSwitchDefault`, deprecated in
v20).

1. **Structural Control Flow**, which handles ***conditional template
   blocks***, uses `@switch`, `@case`, and `@default` (v17+) with strict `===`
   checks. Binding a signal to `@let` (v18.1+, stable v19) is *required* for
   narrowing so `@default never;` or `@default never(expr);` (v21.2+, v22)
   catches missing states at compile time.
2. **Dynamic Property Binding**, which sets ***live element states***, binds
   `[disabled]` straight to the active FSM status instead of maintaining a
   duplicate `isButtonDisabled` boolean.

```typescript
// Single discriminated-union signal prevents split-signal nullability errors
export type OrderFlowState =
  | { status: 'VALIDATING_RISK' }
  | { status: 'ORDER_REJECTED'; errorBanner: string }
  | { status: 'ORDER_FILLED'; receipt: OrderReceipt }
  | { status: 'AWAITING_CONFIRMATION' };
```

```html
@let state = orderState();

<!-- 1. Exhaustive structural rendering (compile-checked via @default never) -->
@switch (state.status) {
  @case ('VALIDATING_RISK') {
    <eo-spinner message="Evaluating RiskBucket limits..." />
  }
  @case ('ORDER_REJECTED') {
    <eo-notification type="error" [message]="state.errorBanner" />
  }
  @case ('ORDER_FILLED') {
    <eo-execution-receipt [receipt]="state.receipt" />
  }
  @case ('AWAITING_CONFIRMATION') {
    <p>Review AllocationTier sizing before confirming.</p>
  }
  @default never(state);
}

<!-- 2. Dynamic button state derived directly from FSM status -->
<button
  type="button"
  (click)="submitOrder()"
  [disabled]="state.status !== 'AWAITING_CONFIRMATION'">
  Confirm ExecutionRule
</button>
```

> [!NOTE]
> Storing payload fields (`errorBanner`, `receipt`) directly on each union
> branch avoids `TS2322` nullability errors under `strictTemplates: true` when
> child inputs use `input.required()`. Verified against official documentation
> on 2026-12-06
> ([Angular Control Flow](https://angular.dev/guide/templates/control-flow)).
