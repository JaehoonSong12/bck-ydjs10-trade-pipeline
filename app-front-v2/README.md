# Equity Orchestrator Frontend v2 -- Moderate Community Standard

Equity Orchestrator is structured in Stage 2 using the official Style Guide and
the most widely adopted Angular community production conventions, without yet
introducing formal state machines, dedicated Facade layers, or monorepo tools.
Stage 1 scaling limits are resolved with built-in Angular primitives through
unidirectional data flow, feature-area folders, signal state services,
Smart/Dumb component boundaries, functional middleware, and lookup
dictionaries.

## Unidirectional Data Flow and Change Detection

**Unidirectional Data Flow**, which enforces ***one-way data flow***, applies
the Flux and Redux cycle so state flows downward from services and user actions
flow upward from templates. Because direction never reverses mid-render, broken
renders and change-detection bugs are avoided.

### Downward Data and Upward Event Cycle

State updates and **DOM** (**D**ocument **O**bject **M**odel) events follow
separate paths. Visual components treat domain state as read-only and request
changes through events instead of editing shared state directly.

1. Data moves down from a signal state service through a smart feature
   component to a dumb presentational component.
2. Events move up from a presenter's DOM click through a container handler back
   to the state service command method.

```mermaid
flowchart LR
    Store["Signal State Service (Source of Truth)"] -->|"State down"| Container["Feature Component (Smart)"]
    Container -->|"Data down"| Presenter["UI Component (Dumb)"]
    Presenter -->|"DOM event up"| Container
    Container -->|"Command call up"| Store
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
  marking the component and ancestor views up to the root while skipping
  unrelated `OnPush` sibling subtrees.
- A component is marked via `ChangeDetectorRef.markForCheck()` or `AsyncPipe`.
- A signal read in the template changes, updating only components reading that
  signal.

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
  throws `NG0600`), while late writes in `ngAfterViewInit` are avoided.

## Feature Structure and Service-with-a-Signal State

Standard single-app Angular projects organize code by business feature area
rather than dumping all components or services into global root folders.

### Feature Folders and Lazy Routing

The official [Angular Style Guide](https://angular.dev/style-guide) organizes
`src/app/` into feature areas (such as `order-execution/`, `watchlist/`,
`portfolio/`) loaded lazily via `loadComponent` or `loadChildren`, paired with
route-level `errorComponent` fallbacks.

- Within a standard Angular **CLI** (**C**ommand-**L**ine **I**nterface)
  feature folder, teams commonly group files into `services/` (state and API
  clients), `containers/` (often named `pages/` or `views/` for smart routed
  screens), and `components/` (dumb reusable UI widgets), or keep small
  features flat inside one feature folder.
- Because a single Angular CLI project (`angular.json`) allows any file to
  import another via relative paths (`../services/...`), teams wanting
  automated import checks without a monorepo can add
  [Sheriff](https://github.com/sheriff-arch/sheriff)
  (`@sheriff-arch/sheriff-core`).

### Service-with-a-Signal and Dependency Injection Scopes

Instead of adopting an external store library immediately, the standard Angular
community pattern holds private writable signals inside an injectable service
and exposes read-only state plus explicit command methods. Angular's **DI**
(**D**ependency **I**njection) tree implements the **Singleton and Scoped
Instance Pattern**, which sets ***shared service lifetime***, across three
scopes.

- `@Service()` (Angular v22+, `inject()`-only root singleton shorthand) or
  `@Injectable({ providedIn: 'root' })` shares one tree-shakeable app singleton
  in the root `EnvironmentInjector`.
- Adding a service to a route's `providers` array (using
  `@Service({ autoProvided: false })` or `@Injectable()`) scopes one instance
  to that route tree (automatic teardown on navigation away uses
  `withAutoCleanupInjectors()`, stable in v22.2).
- Adding a service to a component's `providers` array creates an isolated
  `ElementInjector` instance destroyed automatically with that component.

```typescript
// services/basket-state.ts -- Service-with-a-Signal with stale-load cancel
import { HttpClient } from '@angular/common/http';
import { Injectable, computed, inject, signal } from '@angular/core';
import { Subscription, map } from 'rxjs';

export interface PositionBasketDto {
  basket_id: string;
  ticker: string;
  notional_usd: number;
}

export interface PositionBasket {
  id: string;
  symbol: string;
  notionalUsd: number;
}

@Injectable({ providedIn: 'root' })
export class BasketStateService {
  private readonly http = inject(HttpClient);
  private readonly itemsSignal = signal<PositionBasket[]>([]);
  private readonly loadingSignal = signal(false);
  private readonly errorSignal = signal<string | null>(null);
  private activeLoad: Subscription | null = null;

  readonly items = this.itemsSignal.asReadonly();
  readonly loading = this.loadingSignal.asReadonly();
  readonly error = this.errorSignal.asReadonly();
  readonly totalNotional = computed(() =>
    this.itemsSignal().reduce((sum, b) => sum + b.notionalUsd, 0),
  );

  loadBaskets(): void {
    this.activeLoad?.unsubscribe();
    this.loadingSignal.set(true);
    this.errorSignal.set(null);
    this.activeLoad = this.http
      .get<PositionBasketDto[]>('/api/baskets')
      .pipe(
        map((rows) =>
          rows.map((r) => ({
            id: r.basket_id,
            symbol: r.ticker,
            notionalUsd: r.notional_usd,
          })),
        ),
      )
      .subscribe({
        next: (baskets) => {
          this.itemsSignal.set(baskets);
          this.loadingSignal.set(false);
        },
        error: () => {
          this.errorSignal.set('BASKETS_LOAD_FAILED');
          this.loadingSignal.set(false);
        },
      });
  }
}
```

## Smart and Dumb Components with Safe Modal Handling

Splitting stateful screen wiring from passive markup implements the
**Container/Presenter Pattern**, which enforces ***smart-versus-dumb
separation***, keeping views testable and reusable.

- A **Feature Component**, which acts as a ***smart page coordinator***,
  injects state services, coordinates sibling widgets through the **Mediator
  Pattern**, which coordinates ***decoupled sibling widgets*** without direct
  child-to-child coupling, and invokes imperative overlays such as
  `MatDialog.open()`.
- A **UI Component**, which renders ***dumb visual elements***, is named
  strictly after the visual widget (domain-agnostic, such as
  `ConfirmModalComponent`), communicates only via `readonly input()`,
  `readonly output()`, `MAT_DIALOG_DATA`, and `MatDialogRef`, applies **BEM**
  (**B**lock, **E**lement, **M**odifier) CSS classes, and never injects
  business services.
- Using `inject()` over constructor injection is *preferred*, setting
  `type="button"` on non-submit buttons prevents unintended form posts, and
  guarding `dialogRef` plus closing active modals on teardown prevents
  duplicate or orphaned dialogs.
- Official Angular guidance states `effect()` should be the last API reached
  for, strictly to sync signals with imperative non-signal APIs such as
  `MatDialog` (wrapping `dialog.open()` in `untracked()` avoids hidden signal
  tracking inside `effect()`, paired with `onCleanup`), never to copy state
  between signals.
- When subscribing to long-lived **RxJS** (**R**eactive E**x**tensions for
  **J**ava**S**cript) streams such as `BehaviorSubject`, automatic cleanup via
  `takeUntilDestroyed()` (stable since v19, passing an injected `DestroyRef`
  when outside constructor or field contexts to avoid `NG0203`) or conversion
  via `toSignal(obs$, { requireSync: true })` is *required*.

```typescript
// components/confirm-modal/confirm-modal.ts -- Dumb domain-agnostic UI modal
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

> [!NOTE]
> The [BEM Naming Convention](https://en.bem.info/methodology/naming-convention/)
> groups CSS by block (`confirm-modal`), element (`confirm-modal__actions`),
> and modifier (`confirm-modal__btn--disabled` or `confirm-modal__btn_disabled`)
> while forbidding nested elements (`block__elem1__elem2`). Isolating services
> also lets unit tests verify business calls without rendering
> [Angular Material Dialog](https://material.angular.dev/components/dialog/overview)
> overlays.

## Core Idiomatic Angular Patterns for Production Apps

Stage 2 adopts the built-in **GoF** (**G**ang **o**f **F**our) patterns that
Angular supports natively without external frameworks.

- **Adapter Pattern**, which performs ***data format mapping***, converts Java
  Spring Boot **DTO** (**D**ata **T**ransfer **O**bject) JSON into immutable
  frontend models (`PositionBasket`, `ExecutionRule`) inside `services` via
  RxJS `map()` or an `httpResource` `parse` schema validator (such as Zod or
  Valibot), because `HttpClient.get<T>()` is only an unchecked compile-time
  assertion.
- **Chain of Responsibility Pattern**, which forms an ***ordered request
  chain***, uses functional `HttpInterceptorFn` pipelines via
  `provideHttpClient(withInterceptors([...]))` plus `HttpContextToken` metadata.
  Functional interceptors are *recommended* over class interceptors, cloning
  requests with `req.clone()` is *required* for safe retries, and auth headers
  must check a trailing-slash API prefix so tokens never leak to third-party
  market endpoints.
- **Proxy Pattern**, which adds ***route access checks***, uses functional
  guards (`CanActivateFn`, `CanActivateChildFn`, `CanDeactivateFn` for unsaved
  tickets, and `CanMatchFn`) returning `MaybeAsync<GuardResult>` (`boolean`,
  `UrlTree`, or `RedirectCommand`, synchronously or via `Promise`/`Observable`).
  - Server-side authorization remains *mandatory* because browser code can be
    modified.
  - `CanMatchFn` falls through to later matching routes on `false`, async
    guards in one array run concurrently (order sets priority only), and piping
    `defaultIfEmpty(false)` is *required* on observables that may finish empty.
- **Composite Pattern**, which builds ***nested object trees***, appears in
  Angular's component tree and Reactive Forms (`AbstractControl` across
  `FormControl`, `FormGroup`, and `FormArray`). Production forms use Signal
  Forms (`FormRoot`, `submit()`, and custom `FormValueControl`) in v22 or
  strictly typed `NonNullableFormBuilder` Reactive Forms in v21.
- **Decorator Pattern**, which adds ***reusable host behavior***, uses
  Attribute Directives and `hostDirectives` (applied statically at compile time
  for standalone directives) to attach styling or guards without editing
  component classes.
- **Content Projection Pattern**, which injects ***custom template slots***,
  uses `<ng-content>` and `ngTemplateOutlet` to compose reusable layout shells
  such as Material dialog cards.
- **Observer Pattern**, which sends ***automatic change updates***, pairs
  Angular Signals (`signal()`, `computed()`, `effect()`) for cached UI state
  with RxJS `Observable` (`toSignal()`, `rxResource()` stable in v22) for async
  HTTP and event-driven market feeds.
- **Pipe Transformation Pattern**, which handles ***inline display
  formatting***, uses stateless pure Angular pipes (`pure: true` default,
  distinct from stateful impure `AsyncPipe`) with `|` in templates while
  keeping shared TypeScript formatters (`formatCurrency`, `formatNumber`) as
  plain functions outside templates.

```typescript
// Chain of Responsibility -- Origin-scoped functional HTTP interceptor
import { HttpInterceptorFn } from '@angular/common/http';
import { InjectionToken, inject } from '@angular/core';
import { AuthTokenStore } from '../services/auth-token.store';

export const API_BASE_URL = new InjectionToken<string>('equity.api.baseUrl');

export const authHeaderInterceptor: HttpInterceptorFn = (req, next) => {
  const apiBaseUrl = inject(API_BASE_URL);
  const trustedPrefix = apiBaseUrl.endsWith('/')
    ? apiBaseUrl
    : `${apiBaseUrl}/`;
  const token = inject(AuthTokenStore).token();
  if (!token || !req.url.startsWith(trustedPrefix)) {
    return next(req);
  }
  return next(
    req.clone({ headers: req.headers.set('Authorization', `Bearer ${token}`) }),
  );
};
```

## Dictionary Lookup Pattern and Localization

Under the **Dictionary Pattern**, which uses a ***code-to-text lookup map***
also known as a Map or Lookup Table, services emit status and reason codes
while the presentation layer maps those codes to user-facing text. The same
lookup approach covers error alerts, success banners, and status notices.

- Putting display text inside business services mixes domain logic with UI
  duties, blocks translation, and clutters components with long `switch` or
  `if`/`else` chains.
- A total TypeScript `Record<Code, string>` over a finite literal union
  enforces completeness at compile time, whereas a `??` fallback string is
  needed only on `Partial<Record<...>>` or index-signature maps such as
  `Record<string, string>` under `noUncheckedIndexedAccess: true`.
- For multi-locale apps, **i18n** (internationalization) replaces static maps
  with either Angular's compile-time `i18n` attribute and `$localize` tagged
  strings or runtime pipe libraries such as ngx-translate
  (`{{ 'ERRORS.' + code | translate }}`) and Transloco
  (`{{ 'ERRORS.' + code | transloco }}`).

The table below summarizes the moderate production conventions added in Stage 2.

| Concern | Stage 2 Community Standard | Key Angular Primitive |
| --- | --- | --- |
| State flow | Unidirectional Flux cycle | `OnPush`, immutable signals, `computed()` |
| Folder layout | Feature areas + lazy routes | `loadComponent`, `services`/`components` |
| Shared state | Service-with-a-Signal | Private `signal()` + `.asReadonly()` |
| UI reuse | Smart/Dumb + BEM + `<ng-content>` | `readonly input()`, `output()`, `MatDialog` |
| HTTP & routing | Origin interceptor, DTO parse, guards | `HttpInterceptorFn`, `CanActivateFn`, `map()` |
| Display copy | Dictionary lookup + pure pipes | `Record<Code, string>`, `PipeTransform`, `i18n` |

## Limits of Stage 2 (Motivation for Stage 3)

Stage 2 is sufficient for the majority of production Angular apps, yet four
enterprise pain points emerge in complex trading workflows.

- Separate `loading` and `error` signals inside a service can still drift into
  impossible overlapping boolean states during multi-step async order
  lifecycles.
- Native `<button disabled>` silently drops clicks and skips Tab focus when a
  user clicks a blocked `ExecutionRule` expecting an explanation.
- Feature components injecting services directly can still leak domain checks
  into templates, complicating DOM-free ViewModel testing and state refactoring.
- Single-app folders cannot block cross-domain imports in multi-team monorepos
  without formal library boundaries.

> [!NOTE]
> Verified against official documentation on 2026-12-06
> ([Angular OnPush](https://angular.dev/best-practices/skipping-subtrees),
> [Angular NG0100](https://angular.dev/errors/NG0100),
> [Angular Signals](https://angular.dev/guide/signals),
> [Angular Effects](https://angular.dev/guide/signals/effect),
> [Angular RxJS Interop](https://angular.dev/ecosystem/rxjs-interop),
> [Angular Interceptors](https://angular.dev/guide/http/interceptors),
> [Angular Route Guards](https://angular.dev/guide/routing/route-guards),
> [Angular Directive Composition](https://angular.dev/guide/directives/directive-composition-api),
> [Angular Pipes](https://angular.dev/guide/templates/pipes),
> [Angular i18n](https://angular.dev/guide/i18n)).
