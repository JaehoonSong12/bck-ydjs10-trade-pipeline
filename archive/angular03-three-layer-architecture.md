# Three-Layer Architecture and Enterprise Structure

Business logic is placed in an **FSM** (**F**inite **S**tate **M**achine),
which provides ***single-state workflow control***, and visual markup in
Angular Material through the **Container/Presenter Pattern**, which enforces
***smart-versus-dumb separation***. This three-layer split prevents oversized
components mixing **DOM** (**D**ocument **O**bject **M**odel) updates, modal
lifecycles, and domain rules.

## Architectural Layers and Enterprise Naming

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

## Modal Handling and Subscription Cleanup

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

## Nx Libraries Versus Standard Angular Folders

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
