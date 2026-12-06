# Equity Orchestrator Frontend v3 -- Enterprise Architecture

Stage 1 and Stage 2 are extended in Stage 3 into a maximum-discipline
enterprise architecture for Equity Orchestrator's high-stakes trading
workflows. Illegal UI states are eliminated and multi-team scaling is enabled
through deterministic **FSM** (**F**inite **S**tate **M**achine) services,
which provide ***single-state workflow control***, TypeScript discriminated
unions, Facade layering, Action Rejection, explicit **MVVM**
(**M**odel-**V**iew-**V**iew**M**odel) state projection, pluggable **DI**
(**D**ependency **I**njection) strategies, and Nx monorepo boundaries.

## Deterministic State Machines and Exhaustive Control Flow

Driving template conditions from one FSM removes conflicting UI states across
multi-step workflows such as asynchronous order lifecycle tracking and
`ExecutionRule` verification.

### Eliminating Boolean Explosion

**Boolean Explosion**, which means ***overlapping boolean flags***, occurs when
components or services track separate booleans such as `isLoading`,
`isSubmitted`, and `hasError`. Because `n` flags create `2^n` combos, broken
states appear easily, such as a loading spinner beside a fatal error banner.

- An FSM allows only one active state at a time, so only one legal screen state
  can exist.
- Under the **Golden Rule**, which enforces ***clean logic separation***, the
  FSM owns system state in TypeScript while the HTML template owns visual
  layout.
- Keeping state transitions out of templates and UI details (buttons, CSS
  classes, alert text) out of the FSM is *mandatory*.

### State Pattern and Exhaustive Template Narrowing

Under the **State Pattern**, which drives ***state-based behavior***, modeling
state with a TypeScript **Discriminated Union**, which defines ***tagged state
variants***, is *recommended* over flat nullable fields so invalid pairs (such
as `IDLE` carrying an error) cannot compile.

1. **Structural Control Flow**, which handles ***conditional template
   blocks***, uses `@switch`, `@case`, and `@default` (v17+) with strict `===`
   equality checks, replacing legacy `*ngIf` (structural directive) and
   `NgSwitch` (`[ngSwitch]` attribute directive with `*ngSwitchCase` and
   `*ngSwitchDefault`, deprecated in v20). Binding a signal read to `@let`
   (v18.1+, stable v19) is *required* for TypeScript type narrowing across
   branches so `@default never;` or `@default never(expr);` (v21.2+, v22)
   catches missing union states at compile time.
2. **Dynamic Property Binding**, which sets ***live element states***, binds
   `[disabled]` straight to the active FSM status instead of maintaining a
   duplicate `isButtonDisabled` boolean.

```typescript
// Single discriminated-union signal prevents split-signal TS2322 nullability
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
> branch avoids `TS2322` errors under `strictTemplates: true` when child inputs
> use `input.required()`. Verified against official documentation on 2026-12-06
> ([Angular Control Flow](https://angular.dev/guide/templates/control-flow),
> [TypeScript Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#discriminated-unions)).

## Enterprise Facade, Feature, and UI Layering

The informal labels FSM, Container, and Presenter mix math, structure, and UI
terms. Enterprise apps shaped by **NgRx**, which provides ***reactive state
management***, standardize on the Facade, Feature, and UI convention across the
three-layer **Container/Presenter Pattern**, which enforces
***smart-versus-dumb separation***.

- **Facade Pattern** (`[Feature]Facade` or `[Feature]Store`), which provides a
  ***simple single entry***, hides the internal FSM, **RxJS** (**R**eactive
  E**x**tensions for **J**ava**S**cript) streams, or signals behind read-only
  state and action methods, also acting as a Mediator syncing sibling views
  (such as order and risk panels) with zero **DOM** (**D**ocument **O**bject
  **M**odel) or `MatDialog` code.
- **Feature Component** (`[Feature]Component`), which acts as a ***smart page
  coordinator***, injects only the Facade, passes data down, sends events up,
  and opens imperative modals safely (wrapping `dialog.open()` in `untracked()`
  to avoid hidden signal tracking inside `effect()`).
- **UI Component** (`[Element]Component`), which renders ***dumb visual
  elements***, is named strictly after the visual widget (domain-agnostic, such
  as `ConfirmModalComponent`), applies **BEM** (**B**lock, **E**lement,
  **M**odifier) CSS classes, and never injects a Facade or FSM.

Each informal label maps to an enterprise name and 2025-style filename below
(classic `.component.ts` suffixes remain opt-in via
`--file-name-style-guide=2016`).

| Informal Term | Enterprise Name | Typical File Names (2025 Style) | Core Responsibility |
| --- | --- | --- | --- |
| FSM Service | Facade or Store | `order.facade.ts`, `order.fsm.ts` | State, rules, HTTP I/O |
| Container | Feature Component | `order-execution.ts` | Facade glue, modal control |
| Presenter | UI Component | `confirm-modal.ts` | Visual DOM and BEM styles |

```typescript
// 1. services/order.fsm.ts -- Guarded pure FSM with zero DOM imports
import { Injectable, signal } from '@angular/core';

export type OrderStatus = 'IDLE' | 'REQUIRES_CONFIRMATION' | 'SUBMITTING';
export type OrderEvent = 'INITIATE_ORDER' | 'CONFIRM_ORDER' | 'CANCEL_ORDER';

@Injectable({ providedIn: 'root' })
export class OrderFsm {
  private readonly statusState = signal<OrderStatus>('IDLE');
  readonly status = this.statusState.asReadonly();

  dispatch(event: OrderEvent): void {
    switch (this.statusState()) {
      case 'IDLE':
        if (event === 'INITIATE_ORDER') {
          this.statusState.set('REQUIRES_CONFIRMATION');
        }
        break;
      case 'REQUIRES_CONFIRMATION':
        if (event === 'CONFIRM_ORDER') {
          this.statusState.set('SUBMITTING');
        } else if (event === 'CANCEL_ORDER') {
          this.statusState.set('IDLE');
        }
        break;
      case 'SUBMITTING':
        break;
    }
  }
}
```

```typescript
// 2. services/order.facade.ts -- Encapsulated state gateway
import { Injectable, inject } from '@angular/core';
import { OrderFsm } from './order.fsm';

@Injectable({ providedIn: 'root' })
export class OrderFacade {
  private readonly fsm = inject(OrderFsm);
  readonly status = this.fsm.status;

  initiateOrder(): void {
    this.fsm.dispatch('INITIATE_ORDER');
  }

  confirmOrder(): void {
    this.fsm.dispatch('CONFIRM_ORDER');
  }

  cancelOrder(): void {
    this.fsm.dispatch('CANCEL_ORDER');
  }
}
```

```typescript
// 3. containers/order-execution.ts -- Smart Feature Component
import { Component, effect, inject, untracked } from '@angular/core';
import { MatDialog, MatDialogRef } from '@angular/material/dialog';
import {
  ConfirmModalComponent,
  ConfirmModalData,
  ConfirmModalResult,
} from '../components/confirm-modal/confirm-modal';
import { OrderFacade } from '../services/order.facade';

@Component({
  selector: 'eo-order-execution',
  template: `<button type="button" (click)="onInitiate()">Stage Rule</button>`,
})
export class OrderExecutionComponent {
  private readonly facade = inject(OrderFacade);
  private readonly dialog = inject(MatDialog);
  private dialogRef: MatDialogRef<
    ConfirmModalComponent,
    ConfirmModalResult
  > | null = null;

  constructor() {
    effect((onCleanup) => {
      if (this.facade.status() !== 'REQUIRES_CONFIRMATION' || this.dialogRef) {
        return;
      }

      let closedByCleanup = false;
      const ref = untracked(() =>
        this.dialog.open<
          ConfirmModalComponent,
          ConfirmModalData,
          ConfirmModalResult
        >(ConfirmModalComponent, {
          data: { title: 'Confirm ExecutionRule', body: 'CORE_EQUITIES (T1)' },
        }),
      );
      this.dialogRef = ref;

      // afterClosed() completes automatically upon dismissal
      ref.afterClosed().subscribe((result) => {
        if (this.dialogRef === ref) {
          this.dialogRef = null;
        }
        if (closedByCleanup) {
          return;
        }
        if (result === 'CONFIRM') {
          this.facade.confirmOrder();
        } else {
          this.facade.cancelOrder();
        }
      });

      onCleanup(() => {
        closedByCleanup = true;
        ref.close();
        if (this.dialogRef === ref) {
          this.dialogRef = null;
        }
      });
    });
  }

  protected onInitiate(): void {
    this.facade.initiateOrder();
  }
}
```

Isolating `OrderFsm` behind `OrderFacade` enables pure TypeScript unit tests
for order flows, error paths, and Proxy route guards (checking FSM status
before route activation) without rendering Material dialog overlays.

## Command and Action Rejection Pattern

Native HTML `<button disabled>` blocks clicks and keyboard presses and skips
Tab focus, preventing any feedback toast when a user clicks an unavailable
`ExecutionRule` button. The **Command and Action Rejection Pattern**, which
handles ***blocked button feedback***, routes typed user actions through the
Facade and FSM using **WAI-ARIA** (**W**eb **A**ccessibility **I**nitiative -
**A**ccessible **R**ich **I**nternet **A**pplications) `aria-disabled="true"`.

1. The `<button type="button">` is kept natively enabled so clicks and
   Enter/Space keys still fire, while `[attr.aria-disabled]`, `aria-describedby`
   help text, and a CSS modifier class are bound.
2. Manual disabled styling (including `@media (forced-colors: active)` with
   `opacity: 1` so `GrayText` is not double-dimmed) is *required*, and
   `pointer-events: none` alone is avoided because keyboard keys still trigger
   clicks.
3. Every `(click)` event is sent to the Facade regardless of button styling.
4. Eligibility is checked by the FSM, which moves to a temporary `ERROR` state
   carrying an error code and `attemptId` so a persistent `role="alert"` live
   region announces each blocked click reliably.

```typescript
// services/execution.model.ts -- Discriminated union for notices and errors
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
// services/execution.fsm.ts -- Guarded FSM with temporary rejection state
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
    if (event !== 'APPLY_CLICKED' || this.stateSignal().status === 'PROCESSING') {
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

```typescript
// containers/execution-rule.ts -- Dictionary + Action Rejection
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
      @for (notice of errorNotices(); track notice.attemptId) {
        <span>{{ notice.text }}</span>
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

  // Tracking by attemptId recreates the text node for repeat alert announcements
  protected readonly errorNotices = computed(() => {
    const state = this.facade.state();
    if (state.status !== 'ERROR') {
      return [];
    }
    return [{ text: ERROR_MESSAGES[state.errorCode], attemptId: state.attemptId }];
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
> ([MDN](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-disabled)).

## State Projection and Explicit MVVM

Multiple UI controls such as alert banners, field errors, and button locks are
often updated at once by one FSM transition. **State Projection**, which
handles ***mapping UI fields*** from one state snapshot, uses the **ViewModel
Pattern**, which provides a ***screen-ready state object***, via a cached
`computed()` signal (or an RxJS `map` stream with `toSignal()`).

### Linear Ownership and Declarative Data Binding

The FSM and ViewModel do not run as parallel peer objects side by side inside
the component, and the FSM never contains a ViewModel. Ownership follows one
linear chain where HTML never reads the FSM directly.

1. The FSM or Facade service (Business Reality) emits only status and reason
   codes with zero knowledge of banners, colors, or text.
2. The Component TypeScript class (Translator) injects the Facade privately,
   builds one local ViewModel via `computed()`, and sends clicks via methods.
3. The Component HTML template (UI Reality) binds only to ViewModel fields.

```mermaid
flowchart LR
    FSM["FSM or Facade (Business Reality)"] -->|"Abstract state"| TS["Component TS (ViewModel Translator)"]
    TS -->|"Projected ViewModel"| HTML["Component HTML (Declarative View)"]
    HTML -->|"UI action"| TS
    TS -->|"dispatch(event)"| FSM
```

- All controls update together from one snapshot, preventing mismatched states
  such as an active submit button beside a blocking risk error.
- HTML templates stay passive readers of plain booleans and strings, so adding
  a new FSM state such as `MARKET_DATA_OFFLINE` changes only TypeScript code.
- Because the FSM holds no ViewModel, the identical service can power a
  command-line runner, native mobile client, or alternate web layout.

The ViewModel Pattern and MVVM are fundamentally the same concept, with MVVM as
the full pattern (originating in Microsoft **WPF** (**W**indows
**P**resentation **F**oundation)) and the ViewModel as the central translator.
MVVM differs from **MVC** (**M**odel-**V**iew-**C**ontroller) and **MVP**
(**M**odel-**V**iew-**P**resenter) through **Declarative Data Binding**, which
enables ***automatic screen updates***. Unlike MVC controllers and MVP
presenters that edit DOM controls directly
(`document.getElementById('btn').disabled = true`), an MVVM ViewModel holds no
view reference and updates templates automatically. The table below contrasts
all three presentation patterns.

| Pattern | Update Style | View Reference in Logic | Angular Mapping |
| --- | --- | --- | --- |
| MVC | Manual controller calls | Controller directs view | Legacy monolithic web apps |
| MVP | Manual presenter contract | Presenter drives view | Manual DOM-binding wrappers |
| MVVM | Declarative data binding | ViewModel unaware of view | FSM, `.ts` ViewModel, `.html` View |

### Explicit MVVM, Testing, and NgRx Scaling

Building a dedicated `view = computed(...)` object does not duplicate MVVM.
Angular supports MVVM natively, but leaving the ViewModel unstructured creates
messy MVVM where logic is scattered across unconnected getters and variables or
the FSM is exposed publicly to HTML.

```typescript
// services/order-risk.model.ts -- Discriminated union shared by both examples
export type RiskReasonCode = 'RISK_BUCKET_EXCEEDED' | 'MISSING_ALLOCATION_TIER';

export type OrderRiskState =
  | { status: 'IDLE' }
  | { status: 'SUBMITTING' }
  | { status: 'VERIFICATION_FAILED'; reasonCode: RiskReasonCode };
```

```typescript
// Messy MVVM (Anti-Pattern) -- Model exposed publicly; HTML checks domain rules
import { Component, inject } from '@angular/core';
import { OrderRiskFacade } from '../services/order-risk.facade';

@Component({
  selector: 'eo-messy-order',
  template: `
    @let state = facade.state();
    <button type="button" [disabled]="state.status !== 'IDLE'">Submit</button>
    @if (
      state.status === 'VERIFICATION_FAILED' &&
      state.reasonCode === 'RISK_BUCKET_EXCEEDED'
    ) {
      <span class="error">RiskBucket limit exceeded.</span>
    }
  `,
})
export class MessyOrderComponent {
  readonly facade = inject(OrderRiskFacade);
}
```

```typescript
// Explicit MVVM (Recommended) -- Private Facade projected into one ViewModel
import { Component, computed, inject } from '@angular/core';
import { OrderRiskFacade } from '../services/order-risk.facade';

@Component({
  selector: 'eo-order-panel',
  template: `
    @let vm = view();
    @if (vm.globalBanner) {
      <div class="alert" role="alert">{{ vm.globalBanner }}</div>
    }

    <label for="alloc-tier">AllocationTier</label>
    <input
      id="alloc-tier"
      type="number"
      class="input"
      [class.input--error]="!!vm.allocationError"
      [attr.aria-invalid]="!!vm.allocationError"
      (input)="onAllocationChange()" />
    @if (vm.allocationError) {
      <span class="error-msg">{{ vm.allocationError }}</span>
    }

    <button type="button" [disabled]="vm.submitDisabled" (click)="onSubmit()">
      Submit Order
    </button>
  `,
})
export class OrderPanelComponent {
  private readonly facade = inject(OrderRiskFacade);

  // Public readonly signal enables ViewModel unit tests without DOM rendering
  readonly view = computed(() => {
    const state = this.facade.state();
    const failed = state.status === 'VERIFICATION_FAILED';

    return {
      globalBanner: failed
        ? 'PositionBasket check failed. Review highlighted controls.'
        : null,
      allocationError: !failed
        ? null
        : state.reasonCode === 'RISK_BUCKET_EXCEEDED'
          ? 'Exceeds RiskBucket maximum exposure.'
          : 'Select a valid AllocationTier.',
      submitDisabled: state.status !== 'IDLE',
    };
  });

  protected onAllocationChange(): void {
    this.facade.resetToIdle();
  }

  protected onSubmit(): void {
    this.facade.submitOrder();
  }
}
```

Messy and explicit MVVM approaches are contrasted across four criteria below.

| Criterion | Messy (Default) MVVM | Explicit MVVM |
| --- | --- | --- |
| Template logic | Checks FSM statuses and codes | Reads plain booleans and strings |
| Refactor scope | FSM edits force HTML rewrites | Edits stay inside `computed()` |
| Unit testing | Needs DOM fixture rendering | Asserts `view()` without DOM setup |
| Encapsulation | Facade or FSM public in HTML | Facade injected privately in class |

- Creating a class that calls `inject()` via bare `new` throws `NG0203`. Using
  `TestBed.runInInjectionContext(() => new OrderPanelComponent())` (configured
  via `TestBed.configureTestingModule`) or standalone
  `runInInjectionContext(injector, fn)` is *required* to test `view()` under
  Vitest (default since Angular v21) without DOM rendering.
- Because `TestBed.runInInjectionContext()` uses the `EnvironmentInjector`,
  components injecting element-scoped tokens (`ElementRef`, `ChangeDetectorRef`)
  or template-bound `input.required()` still need `TestBed.createComponent()`.
- Pure FSM services with no `inject()` calls can be tested with bare `new`.
- Adopting explicit ViewModels is *recommended* as screens grow. This **Local
  State Pattern**, which holds ***component-scoped state***, scales naturally
  into the **Component Store Pattern**, which manages ***local feature
  state*** (`@ngrx/component-store`), or
  **[NgRx SignalStore](https://ngrx.io/guide/signals/signal-store)**
  (`@ngrx/signals`), which provides ***reactive signal stores***.

> [!NOTE]
> Verified against official documentation on 2026-12-06
> ([Angular NG0203](https://angular.dev/errors/NG0203),
> [Angular TestBed](https://angular.dev/api/core/testing/TestBed),
> [Angular runInInjectionContext](https://angular.dev/api/core/runInInjectionContext),
> [Angular Testing](https://angular.dev/guide/testing),
> [Microsoft MVVM](https://learn.microsoft.com/en-us/dotnet/architecture/maui/mvvm)).

## Advanced Dependency Injection Patterns (Factory and Strategy)

When trading algorithms or environment clients must swap cleanly without
editing callers, Angular's DI system replaces boilerplate factories and
strategy registries with typed injection tokens.

- **Factory Pattern**, which enables ***on-demand object creation***, uses an
  `InjectionToken<T>` `factory` or `useFactory` with `inject()` to construct
  environment clients, configs, or `RiskBucket` evaluators at runtime. Using
  `useExisting` aliases an existing provider token in the injector tree,
  whereas `useClass` creates a separate instance.
- **Strategy Pattern**, which supplies ***swappable runtime rules***, pairs an
  `InjectionToken<T>` with `useClass`, `useFactory`, or `multi: true` plugin
  arrays. An `InjectionToken` is *required* because TypeScript interfaces are
  erased at compile time and cannot act as runtime DI keys.

```typescript
// Strategy Pattern -- Pluggable AllocationTier sizing via InjectionToken
import { Injectable, InjectionToken, inject } from '@angular/core';

export interface SizingStrategy {
  calculateShares(notionalUsd: number, sharePrice: number): number;
}

export const SIZING_STRATEGY = new InjectionToken<SizingStrategy>(
  'equity.sizing.strategy',
);

@Injectable()
export class EqualWeightSizingStrategy implements SizingStrategy {
  calculateShares(notionalUsd: number, sharePrice: number): number {
    if (
      !Number.isFinite(notionalUsd) ||
      !Number.isFinite(sharePrice) ||
      notionalUsd <= 0 ||
      sharePrice <= 0
    ) {
      return 0;
    }
    return Math.floor(notionalUsd / sharePrice);
  }
}

// Register both consumer and strategy token to avoid NG0201:
// providers: [
//   PositionPlanner,
//   { provide: SIZING_STRATEGY, useClass: EqualWeightSizingStrategy },
// ]
@Injectable()
export class PositionPlanner {
  private readonly strategy = inject(SIZING_STRATEGY);

  plan(notionalUsd: number, sharePrice: number): number {
    return this.strategy.calculateShares(notionalUsd, sharePrice);
  }
}
```

> [!NOTE]
> Verified against official documentation on 2026-12-06
> ([Angular Hierarchical DI](https://angular.dev/guide/di/hierarchical-dependency-injection),
> [Angular Dependency Providers](https://angular.dev/guide/di/defining-dependency-providers)).

## Nx Monorepo Libraries Versus Standard Angular Folders

Both an Nx **DDD** (**D**omain-**D**riven **D**esign) workspace and a
standard Angular **CLI** (**C**ommand-**L**ine **I**nterface) feature layout
implement the exact same Smart/Dumb unidirectional boundary underneath. The
difference is lint-checked independent libraries versus plain folders in one
app.

- An Nx DDD workspace separates thin app shells (`apps/`) from domain libraries
  (`libs/<domain>/`). Each layer (`data-access`, `feature`, `ui`, `util`) is a
  separate library with `project.json` tags and a `tsconfig.base.json` alias.
- Each Nx library exposes one public entry file (`src/index.ts`), blocking
  external imports of hidden files such as `order.fsm.ts`.
- In Nx, `@nx/enforce-module-boundaries` (ESLint or Oxlint) or
  `npx nx conformance:check` fails **CI** (**C**ontinuous **I**ntegration)
  builds immediately if a `type:ui` library imports a `type:data-access`
  library.
- Nx DDD is *recommended* for multi-team monorepos needing strict import rules
  and affected-only builds, whereas standard Angular CLI folders (with optional
  [Sheriff](https://github.com/sheriff-arch/sheriff)) are *preferred* for
  single-app workbenches like Equity Orchestrator to avoid extra workspace
  setup.

```mermaid
flowchart LR
    Feature["type:feature (Smart Coordinator)"] --> UI["type:ui (Dumb View)"]
    Feature --> Data["type:data-access (Facade and FSM)"]
    Feature --> Util["type:util (Pure Helpers)"]
    UI --> Util
    Data --> Util
    UI -.->|"Blocked by @nx/enforce-module-boundaries"| Data
```

```text
# Real Nx / DDD Monorepo (Independent Libraries)
workspace/
|-- apps/equity-orchestrator/                 # Thin app shell
`-- libs/order-execution/                     # Bounded domain context
    |-- data-access/
    |   |-- project.json                      # tags: ["scope:order", "type:data-access"]
    |   `-- src/
    |       |-- index.ts                      # Exports ONLY OrderFacade (hides order.fsm.ts)
    |       `-- lib/order.fsm.ts
    |-- feature-submit/
    |   |-- project.json                      # tags: ["scope:order", "type:feature"]
    |   `-- src/index.ts
    `-- ui-confirm-modal/
        |-- project.json                      # tags: ["scope:order", "type:ui"]
        `-- src/index.ts

# Standard Angular CLI Single-App Repo (Plain Folders in One Project)
src/app/order-execution/
|-- services/                                 # Plain folder (no project.json or index.ts lock)
|   |-- order.fsm.ts
|   `-- order.facade.ts
|-- containers/                               # Often named pages/ or views/
|   `-- order-execution-page/
`-- components/                               # Dumb visual widgets and modal templates
    `-- confirm-modal/
```

The table below summarizes the practical tradeoffs between both layouts.

| Comparison Point | Nx DDD Libraries | Standard Angular CLI Feature |
| --- | --- | --- |
| Project unit | Separate `libs/` projects | Plain folders under `src/app/` |
| Boundary config | `project.json` tags and `index.ts` | None built in (`angular.json` only) |
| Import syntax | Path aliases (`@eo/order/ui`) | Relative paths (`../services/...`) |
| UI imports FSM | Hard lint and CI build error | Compiles silently without Sheriff |
| Build scope | Affected libraries only | Single application target |
| Best fit | Multi-team monorepos | Single-app workbenches |

> [!NOTE]
> Verified against official documentation on 2026-12-06
> ([Nx Module Boundaries](https://nx.dev/features/enforce-module-boundaries)).

## Complete Three-Stage Pattern Progression Matrix

All nineteen classical **GoF** (**G**ang **o**f **F**our) and frontend
architectural patterns introduced across Stage 1, Stage 2, and Stage 3 are
mapped by progression stage and Equity Orchestrator role in the matrix below.

| Stage | Category | Design Pattern | Angular Primitive | Equity Orchestrator Role |
| --- | --- | --- | --- | --- |
| v1-v2 | Behavioral | Observer | Signals (`v1`), RxJS interop (`v2`) | Reactive UI and live tick feeds |
| v2 | Creational | Singleton / Scoped | `@Service()`, `providedIn`, `providers` | Shared vs modal state |
| v2 | Structural | Adapter | `services` mapper, `httpResource` `parse` | Spring Boot payload mapping |
| v2 | Structural | Composite | Component tree, `AbstractControl` | Nested `PositionBasket` forms |
| v2 | Structural | Decorator | Directives, `hostDirectives` | Reusable badge or guard rules |
| v2 | Structural | Content Projection | `<ng-content>`, `ngTemplateOutlet` | Reusable `MatDialog` shells |
| v2-v3 | Structural | Proxy | `CanActivateFn`, `CanMatchFn` | Route checks on session or FSM |
| v2 | Structural | Pipe Transformation | Pure `PipeTransform` (`\|`) | Currency and tier text |
| v2 | Behavioral | Chain of Responsibility | `HttpInterceptorFn` | Origin-scoped auth headers |
| v2-v3 | Behavioral | Mediator | Feature Component or Facade | Sync sibling order and risk views |
| v2 | Behavioral | Dictionary Lookup | `Record<Code, string>`, `i18n` | Code-to-message lookup |
| v2 | Presentation | Flux Unidirectional | `OnPush`, immutable signals, `output()` | Predictable top-down checks |
| v2-v3 | Presentation | Container / Presenter | Feature vs UI components, `MatDialog` | Smart glue vs dumb modal |
| v3 | Creational | Factory | `InjectionToken`, `useFactory` | Runtime `RiskBucket` client |
| v3 | Structural | Facade | `[Feature]Facade` service | Hide FSM and HTTP from pages |
| v3 | Behavioral | State | Discriminated union FSM + `@switch` | Async order lifecycle |
| v3 | Behavioral | Strategy | `InjectionToken` + `useClass`/`multi` | Swappable `AllocationTier` math |
| v3 | Behavioral | Command / Rejection | `dispatch()` + `aria-disabled` | Explain blocked `ExecutionRule` |
| v3 | Presentation | Explicit MVVM | Private Facade + `computed()` ViewModel | Atomic multi-control panels |
