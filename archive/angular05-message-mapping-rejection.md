# State-to-Message Mapping and Action Rejection

State messages and blocked-button reasons are shown without putting display
text in domain code. Two patterns handle error, success, and status notices
while keeping the **FSM** (**F**inite **S**tate **M**achine), which provides
***single-state workflow control***, free of UI text.

## Discriminated State Context and the Dictionary Pattern

Under the **Dictionary Pattern**, which uses a ***code-to-text lookup map***
also known as a Map or Lookup Table, the FSM emits only status and reason codes
while the UI translates codes into display text. The same map structure covers
error alerts, success banners, and status notices without hardcoding strings in
domain logic.

- Putting display text in the FSM mixes domain logic with UI duties.
- Translation becomes hard because strings are buried inside state code.
- Components grow cluttered with long `switch` or `if`/`else` chains.

Using a TypeScript **Discriminated Union**, which defines ***tagged state
variants***, is *recommended* over a flat nullable `errorCode` field so invalid
combinations such as `IDLE` carrying an error fail at compile time.

```typescript
// services/execution.model.ts -- Discriminated union prevents invalid states
export type ExecutionErrorCode =
  | 'MISSING_ALLOCATION_TIER'
  | 'RISK_BUCKET_EXCEEDED'
  | 'MARKET_DATA_OFFLINE';

export type ExecutionNoticeCode = 'RULE_APPLIED' | 'ORDER_STAGED';

export type ExecutionState =
  | { status: 'IDLE' }
  | { status: 'PROCESSING' }
  | { status: 'SUCCESS'; noticeCode: ExecutionNoticeCode }
  | { status: 'ERROR'; errorCode: ExecutionErrorCode; attemptId: number };
```

```typescript
// services/execution.fsm.ts -- Guarded FSM supporting temporary rejections
import { Injectable, signal } from '@angular/core';
import { ExecutionState } from './execution.model';

@Injectable({ providedIn: 'root' })
export class ExecutionFsm {
  private readonly stateSignal = signal<ExecutionState>({ status: 'IDLE' });
  private readonly allocationSelected = signal(false);
  private attempts = 0;

  readonly state = this.stateSignal.asReadonly();
  readonly hasValidTier = this.allocationSelected.asReadonly();

  dispatch(event: 'APPLY_CLICKED'): void {
    if (this.stateSignal().status === 'PROCESSING') {
      return;
    }
    if (!this.allocationSelected()) {
      this.attempts += 1;
      // Temporary ERROR state with attemptId forces repeat alert updates
      this.stateSignal.set({
        status: 'ERROR',
        errorCode: 'MISSING_ALLOCATION_TIER',
        attemptId: this.attempts,
      });
      return;
    }
    this.stateSignal.set({ status: 'PROCESSING' });
  }
}
```

> [!NOTE]
> For multi-locale apps, **i18n** (internationalization) replaces static maps
> with either Angular's compile-time `i18n` attribute and `$localize` tagged
> strings or runtime pipe libraries such as ngx-translate
> (`{{ 'ERRORS.' + code | translate }}`) and Transloco
> (`{{ 'ERRORS.' + code | transloco }}`). A fallback string (`??`) is only
> needed on `Partial<Record<...>>` or under `noUncheckedIndexedAccess: true`
> because a total `Record<ExecutionErrorCode, string>` is checked at compile
> time.

## Action Rejection for Logically Disabled Controls

Native HTML `<button disabled>` blocks clicks and keyboard presses and skips
Tab focus, preventing any feedback message when a user clicks an unavailable
Apply button.

The **Action Rejection Pattern**, which handles ***blocked button feedback***,
replaces native `disabled` with **WAI-ARIA** (**W**eb **A**ccessibility
**I**nitiative - **A**ccessible **R**ich **I**nternet **A**pplications)
`aria-disabled="true"` in four steps.

1. The `<button type="button">` is kept natively enabled so clicks and
   Enter/Space keys still fire, while `[attr.aria-disabled]`, `aria-describedby`
   help text, and a CSS modifier class are bound.
2. Manual disabled styling (including `@media (forced-colors: active)` with
   `opacity: 1` so `GrayText` is not double-dimmed) is *required*, and
   `pointer-events: none` alone is avoided because keyboard keys still trigger
   clicks.
3. Every `(click)` event is sent to the **Facade**, which provides a ***simple
   state gateway***, regardless of button styling.
4. Eligibility is checked by the FSM, which moves to a temporary `ERROR` state
   carrying an error code and `attemptId` so a persistent `role="alert"` live
   region announces each blocked click reliably.

```typescript
// containers/execution-rule.component.ts -- Dictionary + Action Rejection
import { Component, computed, inject } from '@angular/core';
import { ExecutionFacade } from '../services/execution.facade';
import { ExecutionErrorCode } from '../services/execution.model';

const ERROR_MESSAGES: Record<ExecutionErrorCode, string> = {
  MISSING_ALLOCATION_TIER:
    'Select a valid AllocationTier before applying this ExecutionRule.',
  RISK_BUCKET_EXCEEDED:
    'Order notional exceeds the configured RiskBucket threshold.',
  MARKET_DATA_OFFLINE:
    'Market data stream is unreachable. Retry after connection recovery.',
};

@Component({
  selector: 'eo-execution-rule',
  template: `
    <div class="error-toast" role="alert" aria-live="assertive">
      @if (errorNotice(); as notice) {
        <span [attr.data-attempt]="notice.attemptId">{{ notice.text }}</span>
      }
    </div>
    <button
      type="button"
      class="rule-bar__apply-btn"
      [class.rule-bar__apply-btn--disabled]="!canApply()"
      [attr.aria-disabled]="!canApply()"
      aria-describedby="apply-rule-hint"
      (click)="onApplyClick()">
      Apply ExecutionRule
    </button>
    <span id="apply-rule-hint" class="sr-only">
      Requires a selected AllocationTier.
    </span>
  `,
})
export class ExecutionRuleComponent {
  private readonly facade = inject(ExecutionFacade);

  protected readonly canApply = computed(
    () =>
      this.facade.hasValidTier() && this.facade.state().status !== 'PROCESSING',
  );

  protected readonly errorNotice = computed(() => {
    const state = this.facade.state();
    if (state.status !== 'ERROR') {
      return null;
    }
    return {
      text: ERROR_MESSAGES[state.errorCode],
      attemptId: state.attemptId,
    };
  });

  protected onApplyClick(): void {
    this.facade.dispatch('APPLY_CLICKED');
  }
}
```

```css
/* Manual disabled appearance with forced-colors contrast reset */
.rule-bar__apply-btn--disabled,
.rule-bar__apply-btn[aria-disabled='true'] {
  opacity: 0.55;
  cursor: not-allowed;
}

@media (forced-colors: active) {
  .rule-bar__apply-btn[aria-disabled='true'] {
    opacity: 1;
    border-color: GrayText;
    color: GrayText;
  }
}
```

Native `disabled` and `aria-disabled="true"` differ across five behaviors
listed below.

| Behavior | Native `disabled` Attribute | `aria-disabled="true"` Attribute |
| --- | --- | --- |
| Click and Enter/Space events | Blocked by browser | Fire normally for FSM routing |
| Keyboard Tab focus order | Removed from tab order | Kept for keyboard discovery |
| Default browser dimming | Applied automatically | Must be styled manually in CSS |
| Form submission and `FormData` | Excluded automatically | Needs `type="button"` or `preventDefault` |
| Primary use case | Hard-deactivated controls | Blocked controls needing feedback |

> [!NOTE]
> Verified against official documentation on 2026-12-06
> ([TypeScript Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#discriminated-unions),
> [Angular i18n](https://angular.dev/guide/i18n),
> [MDN](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-disabled)).
