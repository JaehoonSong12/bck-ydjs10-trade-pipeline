# State Projection and Explicit Model-View-ViewModel

Multiple UI controls such as alert banners, field errors, and button locks are
often updated at once by one **FSM** (**F**inite **S**tate **M**achine), which
provides ***single-state workflow control***. Explicit **MVVM**
(**M**odel-**V**iew-**V**iew**M**odel) state mapping handles these updates in
the component class without putting business logic in HTML.

## Multi-Control State Projection and Linear Boundaries

**State Projection**, which handles ***mapping UI fields*** from one state
snapshot, uses the **ViewModel Pattern**, which provides a ***screen-ready
state object***, via a cached `computed()` signal (or an **RxJS** (**R**eactive
E**x**tensions for **J**ava**S**cript) `map` stream with `toSignal()`).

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

## Declarative Data Binding Versus MVC and MVP

The ViewModel Pattern and MVVM are fundamentally the same concept, with MVVM as
the full pattern (originating in Microsoft **WPF** (**W**indows
**P**resentation **F**oundation)) and the ViewModel as its central translator.
In Angular, the FSM service is the Model, the `.ts` class is the ViewModel, and
the `.html` template is the View.

MVVM differs from **MVC** (**M**odel-**V**iew-**C**ontroller) and **MVP**
(**M**odel-**V**iew-**P**resenter) through **Declarative Data Binding**, which
enables ***automatic screen updates***. Unlike MVC controllers and MVP
presenters that edit **DOM** (**D**ocument **O**bject **M**odel) controls
directly (`document.getElementById('btn').disabled = true`), an MVVM ViewModel
holds no view reference and updates templates automatically. The table below
contrasts all three presentation patterns.

| Pattern | Update Style | View Reference in Logic | Angular Mapping |
| --- | --- | --- | --- |
| MVC | Manual controller calls | Controller directs view | Legacy monolithic web apps |
| MVP | Manual presenter contract | Presenter drives view | Manual DOM-binding wrappers |
| MVVM | Declarative data binding | ViewModel unaware of view | FSM, `.ts` ViewModel, `.html` View |

## Explicit MVVM Versus Default Angular Patterns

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
