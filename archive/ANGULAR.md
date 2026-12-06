# Angular Frontend Architecture for Equity Orchestrator

Equity Orchestrator is a personal stock and **ETF** (**E**xchange-**T**raded
**F**und) trading and portfolio management workbench built with Java (Spring
Boot) and Angular. Multi-tiered position sizing (`AllocationTier`), asset
grouping (`PositionBasket`), risk limits (`RiskBucket`), automated strategy
execution (`ExecutionRule`), asynchronous order lifecycle tracking, and
event-driven market data pipelines are placed in **FSM** (**F**inite **S**tate
**M**achine) services, which provide ***single-state workflow control***, while
Angular components handle display through **MVVM**
(**M**odel-**V**iew-**V**iew**M**odel) state mapping.

## Version Split and Component Architecture

Whether Angular follows **MVC** (**M**odel-**V**iew-**C**ontroller) or MVVM
depends on the major version because AngularJS (v1.x) and modern Angular (v2+)
are two separate frameworks.

- Legacy AngularJS (v1.x) started as MVC with controllers and `$scope` objects.
  Because two-way binding made `$scope` act like a ViewModel, project lead Igor
  Minar called it **MVW** (**M**odel-**V**iew-**W**hatever) to end naming
  arguments.
- Modern Angular (v2+ to current) removed controllers and `$scope` completely.
  The full app is built with **CBA** (**C**omponent-**B**ased
  **A**rchitecture), which uses ***nested UI blocks*** in a tree, while each
  individual component behaves like MVVM inside.

### Horizontal Versus Vertical Separation

Traditional MVC splits an app horizontally across one controller and one large
view, updating UI elements manually. Modern Angular splits an app vertically
into self-contained component units backed by shared services.

- Each TypeScript **Component Class**, which acts as a ***local state
  handler***, stores UI state and click handlers for one visual block.
- Each HTML **Template**, which forms a ***declarative UI view***, renders the
  **DOM** (**D**ocument **O**bject **M**odel) automatically from class state.
- Shared state, FSM rules, and Spring Boot HTTP calls are placed in singleton
  **Services**, which hold ***shared business logic***, registered via
  `@Injectable({ providedIn: 'root' })` (or Angular v22+ `@Service()`), never
  bare `@Injectable()` without a provider.

The table below compares traditional MVC, legacy AngularJS, and modern Angular.

| Framework | Official Structure | Core Building Blocks | Update Style |
| --- | --- | --- | --- |
| Traditional MVC | Horizontal app layers | One controller, one large view | Manual view updates |
| AngularJS (v1.x) | MVW (MVC / MVVM mix) | Controllers and `$scope` | Two-way digest loops |
| Modern Angular (v2+) | CBA (component tree) | Components and Services | Reactive data binding |

### Reactive Composition and Data Boundaries

Parent and child components communicate only through input and output bindings
instead of editing each other directly.

- Parent components pass data down via signal-based `input()` or
  `input.required()` functions (or legacy `@Input()` decorators).
- Child components send user actions upward via `output()` functions (or legacy
  `@Output()`), and custom Angular outputs never bubble up the DOM.
- Two-way `model()` inputs are used only for custom form controls needing
  parent-child value sync.
- Calling `input()`, `output()`, and `model()` only as class field initializers
  is *required* so the Angular compiler detects them at build time.

> [!NOTE]
> Per the [Angular Style Guide](https://angular.dev/style-guide), marking
> `input()`, `output()`, and `model()` fields as `readonly` and template-only
> fields as `protected` is *recommended*. Verified against official
> documentation on 2026-12-06
> ([Angular Inputs](https://angular.dev/guide/components/inputs),
> [Angular Outputs](https://angular.dev/guide/components/outputs)).

## Unidirectional Data Flow and Change Detection

**Unidirectional Data Flow**, which enforces ***one-way data flow***, applies
the Flux and Redux cycle so state moves down from services and user actions
move up from templates. Because flow never reverses mid-render, broken renders
and change-detection errors are prevented.

### Downward Data and Upward Event Cycle

State updates and DOM events follow separate paths. Visual components treat
domain state as read-only and request changes instead of editing shared state
directly.

1. Data moves down from the FSM through a smart container to a dumb presenter.
2. Events move up from a presenter's DOM click through a container handler back
   to the FSM.

```mermaid
flowchart LR
    FSM["FSM Service (Source of Truth)"] -->|"State down"| Container["Feature Container (Subscriber)"]
    Container -->|"Data down"| Presenter["UI Presenter (Renderer)"]
    Presenter -->|"DOM event up"| Container
    Container -->|"Action intent up"| FSM
```

### Top-Down Change Detection and NG0100 Prevention

Angular runs **Change Detection**, which performs ***top-down binding
checks***, across the component tree. New Angular apps default to zoneless
change detection from v21 onward, and **`OnPush`**, which enables ***targeted
subtree refreshes***, is the default strategy since v22 (replacing
`ChangeDetectionStrategy.Eager`, which replaced deprecated `Default` in v21.2).

Under `OnPush`, a subtree refreshes only when one of four triggers occurs.

- A template binding passes a new input reference compared with `Object.is`.
- An event binding, output binding, or `@HostListener` runs in that subtree,
  marking the component and its ancestors up to the root while skipping
  unrelated `OnPush` sibling subtrees.
- A component is marked via `ChangeDetectorRef.markForCheck()` or `AsyncPipe`.
- A signal read in the template changes, updating only components that read it.

In development mode, Angular checks bindings a second time right after
rendering. If a child edits parent state mid-render, or an impure getter or
`ngAfterViewInit` alters bound data,
**ExpressionChangedAfterItHasBeenCheckedError** (`NG0100`), which signals a
***mid-render value change***, is thrown.

- Returning new object references (immutable snapshots) is *mandatory* under
  `OnPush`, because editing an object in place keeps the same reference and
  skips updates.
- Exposing signals via `asReadonly()` blocks outside `.set()` or `.update()`
  calls, though avoiding nested edits remains *required* because `asReadonly()`
  is shallow.
- Computing UI values inside pure `computed()` signals prevents
  derivation-driven `NG0100` errors (writing a signal inside `computed()`
  throws `NG0600`), while late writes in `ngAfterViewInit` must still be
  avoided.

> [!NOTE]
> Verified against official documentation on 2026-12-06
> ([Angular OnPush](https://angular.dev/best-practices/skipping-subtrees),
> [Angular NG0100](https://angular.dev/errors/NG0100),
> [Angular Signals](https://angular.dev/guide/signals)).

## Three-Layer Architecture and Enterprise Structure

Business logic is placed in an FSM and visual markup in Angular Material
through the **Container/Presenter Pattern**, which enforces
***smart-versus-dumb separation***. This three-layer split prevents oversized
components mixing DOM updates, modal lifecycles, and domain rules.

### Architectural Layers and Enterprise Naming

The informal labels FSM, Container, and Presenter mix math, structure, and UI
terms. Enterprise apps shaped by **NgRx**, which provides ***reactive state
management***, use the consistent Facade, Feature, and UI convention instead.

- **Facade** (`[Feature]Facade` or `[Feature]Store`), which provides a
  ***simple state gateway***, hides the FSM, **RxJS** (**R**eactive
  E**x**tensions for **J**ava**S**cript) streams, or signals behind read-only
  state and action methods, with zero DOM or `MatDialog` code.
- **Feature Component** (`[Feature]Component`), which acts as a ***smart page
  coordinator***, injects the facade, passes data down, sends events up, and
  opens modals.
- **UI Component** (`[Element]Component`), which renders ***dumb visual
  elements***, is named strictly after its visual widget (domain-agnostic, such
  as `ConfirmModalComponent`), uses inputs, outputs, and **BEM** (**B**lock,
  **E**lement, **M**odifier) CSS classes, and never injects a facade or FSM.

Each informal label maps to its enterprise name and file role below.

| Informal Term | Enterprise Name | Typical File Names | Core Responsibility |
| --- | --- | --- | --- |
| FSM Service | Facade or Store | `order.facade.ts`, `order.fsm.ts` | State, rules, HTTP I/O |
| Container | Feature Component | `order-execution.component.ts` | Facade glue, modal control |
| Presenter | UI Component | `confirm-modal.component.ts` | Visual DOM and BEM styles |

> [!NOTE]
> The [BEM Naming Convention](https://en.bem.info/methodology/naming-convention/)
> groups CSS by block (`confirm-modal`), element (`confirm-modal__actions`),
> and modifier (`confirm-modal__btn--disabled` or `confirm-modal__btn_disabled`)
> while forbidding nested elements (`block__elem1__elem2`).

### Modal Handling and Subscription Cleanup

Calls to `MatDialog.open()` are isolated in the Feature Component while modal
markup stays in a dumb domain-agnostic UI Component. Using `inject()` over
constructor injection is *preferred*, and keeping a `dialogRef` check plus
cleanup hook is *required* to block duplicate or orphaned modals.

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
// 3. containers/order-execution.component.ts -- Smart Feature Component
import { Component, effect, inject, untracked } from '@angular/core';
import { MatDialog, MatDialogRef } from '@angular/material/dialog';
import {
  ConfirmModalComponent,
  ConfirmModalData,
  ConfirmModalResult,
} from '../components/confirm-modal/confirm-modal.component';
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

```typescript
// 4. components/confirm-modal/confirm-modal.component.ts -- Dumb UI Component
import { Component, inject } from '@angular/core';
import {
  MAT_DIALOG_DATA,
  MatDialogActions,
  MatDialogContent,
  MatDialogRef,
  MatDialogTitle,
} from '@angular/material/dialog';

export interface ConfirmModalData {
  title: string;
  body: string;
}

export type ConfirmModalResult = 'CONFIRM' | 'CANCEL';

@Component({
  selector: 'eo-confirm-modal',
  imports: [MatDialogTitle, MatDialogContent, MatDialogActions],
  template: `
    <h2 mat-dialog-title class="confirm-modal__title">{{ data.title }}</h2>
    <mat-dialog-content class="confirm-modal__body">
      {{ data.body }}
    </mat-dialog-content>
    <mat-dialog-actions class="confirm-modal__actions">
      <button type="button" (click)="close('CANCEL')">Cancel</button>
      <button type="button" (click)="close('CONFIRM')">Confirm</button>
    </mat-dialog-actions>
  `,
})
export class ConfirmModalComponent {
  protected readonly data = inject<ConfirmModalData>(MAT_DIALOG_DATA);
  private readonly dialogRef = inject(
    MatDialogRef<ConfirmModalComponent, ConfirmModalResult>,
  );

  protected close(action: ConfirmModalResult): void {
    this.dialogRef.close(action);
  }
}
```

- Using `effect()` only as a last resort for non-signal APIs such as
  `MatDialog` is *recommended*. Wrapping `dialog.open()` in `untracked()`
  avoids hidden signal tracking, and avoiding signal-to-signal copies inside
  `effect()` is *required*.
- For RxJS streams such as `BehaviorSubject`, using `takeUntilDestroyed()`
  (stable since v19, where passing an injected `DestroyRef` is *required*
  outside constructor or field contexts to avoid `NG0203`) or
  `toSignal(state$, { requireSync: true })` is *required*.
- Isolating `OrderFsm` lets unit tests check order flows, error paths, and
  route guards in TypeScript without rendering
  [Angular Material Dialog](https://material.angular.dev/components/dialog/overview)
  overlays.

### Nx Libraries Versus Standard Angular Folders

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
  `nx conformance:check` fails **CI** (**C**ontinuous **I**ntegration) builds
  immediately if a `type:ui` library imports a `type:data-access` library.
- A standard Angular CLI repo holds one project in `angular.json`, where
  `services/`, `containers/` (or `pages/`/`views/`), and `components/` are
  plain folders under `src/app/<feature>/`.
- Relative imports (`../services/order.fsm`) compile silently in a plain CLI
  app unless an external linter such as
  [Sheriff](https://github.com/sheriff-arch/sheriff)
  (`@sheriff-arch/sheriff-core`) is added.
- Nx DDD is *recommended* for multi-team monorepos needing strict import rules
  and affected-only builds. Standard Angular CLI folders are *preferred* for
  single-app repos like Equity Orchestrator to avoid extra workspace setup.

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
> The current [Angular Style Guide](https://angular.dev/style-guide) advises
> grouping files by feature area rather than global top-level `components/` or
> `services/` buckets, and allows omitting `.component` or `.service` suffixes
> (`order-execution.ts`). Keeping one convention per repo is *preferred*.
> Verified against official documentation on 2026-12-06
> ([Angular Effects](https://angular.dev/guide/signals/effect),
> [Angular RxJS Interop](https://angular.dev/ecosystem/rxjs-interop),
> [Nx Module Boundaries](https://nx.dev/features/enforce-module-boundaries)).

## Finite State Machines for UI Control Flow

Conflicting UI states are removed when template conditions are driven by one
FSM. One active state controls both what appears on screen and which buttons
are enabled.

### Eliminating Boolean Explosion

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

### Structural Control Flow and Dynamic Property Binding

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

## State-to-Message Mapping and Action Rejection

State messages and blocked-button reasons are shown without putting display
text in domain code. Two patterns handle error, success, and status notices
while keeping the FSM free of UI text.

### Discriminated State Context and the Dictionary Pattern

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

### Action Rejection for Logically Disabled Controls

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
3. Every `(click)` event is sent to the Facade regardless of button styling.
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

## State Projection and Explicit Model-View-ViewModel

Multiple UI controls such as alert banners, field errors, and button locks are
often updated at once by one FSM change. Explicit MVVM state mapping handles
these updates in the component class without putting business logic in HTML.

### Multi-Control State Projection and Linear Boundaries

**State Projection**, which handles ***mapping UI fields*** from one state
snapshot, uses the **ViewModel Pattern**, which provides a ***screen-ready
state object***, via a cached `computed()` signal (or an RxJS `map` stream with
`toSignal()`).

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

### Declarative Data Binding Versus MVC and MVP

The ViewModel Pattern and MVVM are fundamentally the same concept, with MVVM as
the full pattern (originating in Microsoft **WPF** (**W**indows
**P**resentation **F**oundation)) and the ViewModel as its central translator.
In Angular, the FSM service is the Model, the `.ts` class is the ViewModel, and
the `.html` template is the View.

MVVM differs from MVC and **MVP** (**M**odel-**V**iew-**P**resenter) through
**Declarative Data Binding**, which enables ***automatic screen updates***.
Unlike MVC controllers and MVP presenters that edit DOM controls directly
(`document.getElementById('btn').disabled = true`), an MVVM ViewModel holds no
view reference and updates templates automatically. The table below contrasts
all three presentation patterns.

| Pattern | Update Style | View Reference in Logic | Angular Mapping |
| --- | --- | --- | --- |
| MVC | Manual controller calls | Controller directs view | Legacy monolithic web apps |
| MVP | Manual presenter contract | Presenter drives view | Manual DOM-binding wrappers |
| MVVM | Declarative data binding | ViewModel unaware of view | FSM, `.ts` ViewModel, `.html` View |

### Explicit MVVM Versus Default Angular Patterns

Building a dedicated `view = computed(...)` object does not duplicate MVVM.
Angular supports MVVM natively, but leaving the ViewModel unstructured creates
messy MVVM where logic is scattered across unconnected getters and variables or
the FSM is exposed publicly to HTML. An explicit ViewModel keeps all display
translation in one TypeScript block.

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
