# Design Pattern Applications in Angular

Classical **GoF** (**G**ang **o**f **F**our) patterns and modern frontend
patterns are built directly into Angular features instead of extra boilerplate
classes. In Equity Orchestrator, Angular's **DI** (**D**ependency
**I**njection), Signals, **RxJS** (**R**eactive E**x**tensions for
**J**ava**S**cript), functional pipelines, and component boundaries cover
Creational, Structural, Behavioral, and Presentation patterns cleanly.

## Creational Patterns via Dependency Injection

Hand-coded singletons and object factories are replaced by Angular's injector
tree, which creates and cleans up service instances automatically.

- **Singleton and Scoped Instance Pattern**, which sets ***shared service
  lifetime***, operates across three scopes.
  - `@Injectable({ providedIn: 'root' })` or `@Service()` (Angular v22+,
    `inject()`-only root singleton shorthand, distinct from Java Spring Boot
    `@Service`) creates one tree-shakeable app singleton in the root
    `EnvironmentInjector`.
  - Adding a service to a route's `providers` array scopes one instance to that
    route tree (automatic teardown on navigation away needs
    `withAutoCleanupInjectors()`, stable in v22.2).
  - Adding a service to a component's `providers` array creates an isolated
    `ElementInjector` instance destroyed automatically with that component.
- **Factory Pattern**, which enables ***on-demand object creation***, uses an
  `InjectionToken<T>` `factory` or `useFactory` with `inject()` to build
  environment clients, configs, or `RiskBucket` evaluators at runtime.
- Using `useExisting` aliases an existing provider token in the injector tree,
  whereas `useClass` creates a separate instance.

> [!NOTE]
> Verified against official documentation on 2026-12-06
> ([Angular Hierarchical DI](https://angular.dev/guide/di/hierarchical-dependency-injection),
> [Angular Dependency Providers](https://angular.dev/guide/di/defining-dependency-providers)).

## Structural Patterns for Decoupling and Composition

Structural patterns shield Angular views from backend changes, compose visual
trees, and keep formatting and access checks out of components.

- **Facade Pattern**, which provides a ***simple single entry***, hides
  internal **FSM** (**F**inite **S**tate **M**achine) services, RxJS stores,
  and HTTP calls behind one `[Feature]Facade` with read-only signals and action
  methods.
- **Adapter Pattern**, which performs ***data format mapping***, uses pure
  TypeScript mappers in `data-access` or `services` (via RxJS `map()`) to turn
  Java Spring Boot **DTO** (**D**ata **T**ransfer **O**bject) JSON into
  immutable frontend models (`PositionBasket`, `ExecutionRule`).
- **Composite Pattern**, which builds ***nested object trees***, appears in
  Angular's recursive component tree and Reactive Forms (`AbstractControl` over
  `FormControl`, `FormGroup`, and `FormArray`).
- **Decorator Pattern**, which adds ***reusable host behavior***, uses
  Attribute Directives and `hostDirectives` (applied statically at compile time
  for standalone directives) to attach styling or guards without modifying
  component classes.
- **Content Projection Pattern**, which injects ***custom template slots***,
  uses `<ng-content>` and `ngTemplateOutlet` to build reusable layout shells
  such as Angular Material dialogs (`<mat-dialog-content>`,
  `<mat-dialog-actions>`).
- **Proxy Pattern**, which adds ***route access checks***, uses functional
  route guards (`CanActivateFn`, `CanActivateChildFn`, `CanDeactivateFn`,
  `CanMatchFn`) returning `MaybeAsync<GuardResult>` (`boolean`, `UrlTree`, or
  `RedirectCommand`, sync or via `Promise`/`Observable`).
  - Server-side authorization remains *mandatory* because browser code can be
    modified.
  - `CanMatchFn` falls through to test later matching routes on `false`. Async
    guards in one array run concurrently (order sets priority only), and piping
    `defaultIfEmpty(false)` is *required* on observables that may finish empty.
- **Pipe Transformation Pattern**, which handles ***inline display
  formatting***, chains stateless pure Angular pipes (`pure: true` default,
  distinct from stateful impure `AsyncPipe`) with `|` in templates.

> [!NOTE]
> Verified against official documentation on 2026-12-06
> ([Angular Directive Composition](https://angular.dev/guide/directives/directive-composition-api),
> [Angular Route Guards](https://angular.dev/guide/routing/route-guards),
> [Angular Pipes](https://angular.dev/guide/templates/pipes)).

## Behavioral Patterns for State, Pipelines, and Rules

Behavioral patterns manage state changes, ordered HTTP middleware, swappable
trading rules in DI, sibling coordination, and blocked button clicks.

- **Chain of Responsibility Pattern**, which forms an ***ordered request
  chain***, uses functional `HttpInterceptorFn` pipelines registered with
  `provideHttpClient(withInterceptors([...]))`. Functional interceptors are
  *recommended* over class interceptors, cloning requests via `req.clone()` is
  *required* for safe retries, and auth headers must be gated to trusted API
  origins.
- **State Pattern**, which drives ***state-based behavior***, pairs FSM
  services (discriminated unions plus `asReadonly()` signals) with `@let`
  (v18.1+, stable v19) and exhaustive `@switch` / `@default never;` (v21.2+,
  v22) blocks to prevent boolean explosion.
- **Strategy Pattern**, which supplies ***swappable runtime rules***, pairs an
  `InjectionToken<T>` with `useClass`, `useFactory`, or `multi: true`. An
  `InjectionToken` is *required* because TypeScript interfaces are erased at
  compile time.
- **Observer Pattern**, which sends ***automatic change updates***, uses
  Signals (`signal()`, `computed()`, `effect()`) for cached UI state and RxJS
  `Observable` with `takeUntilDestroyed()` or `toSignal()` for async HTTP and
  event-driven market feeds.
- **Mediator Pattern**, which coordinates ***decoupled sibling widgets***, lets
  a Feature Component or Facade relay actions between sibling UI components
  without direct child-to-child coupling.
- **Command and Action Rejection Pattern**, which sends ***typed user
  actions***, dispatches events (`dispatch('APPLY_CLICKED')`) from components
  to the Facade and FSM. Logically disabled buttons use **WAI-ARIA** (**W**eb
  **A**ccessibility **I**nitiative - **A**ccessible **R**ich **I**nternet
  **A**pplications) `aria-disabled="true"` so blocked clicks emit error codes
  instead of silent **DOM** (**D**ocument **O**bject **M**odel) drops.
- **Dictionary Lookup Pattern**, which uses ***direct code lookup***, replaces
  long `switch` or `if`/`else` display branches with typed
  `Record<ErrorCode, string>` maps that scale to `$localize` or translation
  pipes (`| translate` or `| transloco`).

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

// Register both the consumer and strategy token to avoid NG0201:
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
> ([Angular Interceptors](https://angular.dev/guide/http/interceptors),
> [Angular Signals](https://angular.dev/guide/signals),
> [Angular Control Flow](https://angular.dev/guide/templates/control-flow),
> [MDN](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-disabled)).

## Presentation Architecture Patterns

Presentation patterns separate workflow logic from plain DOM rendering so
Angular screens stay predictable and easy to unit-test.

- **Flux Unidirectional Flow**, which enforces ***one-way data flow***, routes
  immutable state down from services and events up from templates, matching
  Angular's top-down `OnPush` change detection.
- **Container/Presenter Pattern**, which enforces ***smart-versus-dumb
  separation***, keeps facade injection and `MatDialog.open()` in smart Feature
  Components while dumb UI Components only use `input()`, `output()`,
  `MAT_DIALOG_DATA`, and `MatDialogRef`.
- **MVVM** (**M**odel-**V**iew-**V**iew**M**odel) and **Explicit ViewModel
  Pattern**, which build ***mapped screen state***, convert a private FSM
  snapshot into one cached `computed()` object read by passive HTML templates.
  - Using `TestBed.runInInjectionContext()` (with
    `TestBed.configureTestingModule`) or standalone
    `runInInjectionContext(injector, fn)` is *required* to unit-test `view()`
    for classes calling `inject()` without DOM rendering (avoiding `NG0203`),
    provided no element-scoped tokens (`ElementRef`, `input.required()`) are
    injected.
  - Larger features scale into the **Component Store Pattern**, which manages
    ***local feature state*** (`@ngrx/component-store`), or
    **[NgRx SignalStore](https://ngrx.io/guide/signals/signal-store)**
    (`@ngrx/signals`), which provides ***reactive signal stores***.

> [!NOTE]
> Verified against official documentation on 2026-12-06
> ([Angular NG0203](https://angular.dev/errors/NG0203),
> [Angular TestBed](https://angular.dev/api/core/testing/TestBed),
> [Angular runInInjectionContext](https://angular.dev/api/core/runInInjectionContext),
> [Microsoft MVVM](https://learn.microsoft.com/en-us/dotnet/architecture/maui/mvvm)).

## Pattern Selection Matrix

Each design pattern above is matched to its GoF or architectural group,
verified Angular primitive, and Equity Orchestrator role in the table below.

| Category | Design Pattern | Angular Primitive | Equity Orchestrator Role |
| --- | --- | --- | --- |
| Creational | Singleton / Scoped | `providedIn: 'root'`, `providers` | Shared `OrderFsm` vs modal state |
| Creational | Factory | `InjectionToken`, `useFactory` | Environment market-data client |
| Structural | Facade | `[Feature]Facade` service | Hide FSM and HTTP from pages |
| Structural | Adapter | `services` mapper + RxJS `map()` | Spring Boot DTO to `PositionBasket` |
| Structural | Composite | Component tree, `AbstractControl` | Nested `PositionBasket` forms |
| Structural | Decorator | Directives, `hostDirectives` | Reusable disabled or risk styling |
| Structural | Content Projection | `<ng-content>`, `ngTemplateOutlet` | Reusable `MatDialog` card shells |
| Structural | Proxy | `CanActivateFn`, `CanMatchFn` | Route checks on session or FSM |
| Structural | Pipe Transformation | Pure `PipeTransform` (`\|`) | Currency and `AllocationTier` text |
| Behavioral | Chain of Responsibility | `HttpInterceptorFn` | Origin-scoped auth and retries |
| Behavioral | State | Discriminated union FSM + `@switch` | Async order lifecycle tracking |
| Behavioral | Strategy | `InjectionToken` + `useClass`/`multi` | Swappable `AllocationTier` sizing |
| Behavioral | Observer | Signals + RxJS interop | Reactive UI and live tick feeds |
| Behavioral | Mediator | Feature Component or Facade | Sync sibling order and risk views |
| Behavioral | Command / Rejection | `dispatch()` + `aria-disabled` | Explain blocked `ExecutionRule` |
| Behavioral | Dictionary Lookup | `Record<Code, string>` / `$localize` | Map codes to alert and status copy |
| Presentation | Flux Unidirectional | Signals down, `output()` up | Predictable `OnPush` updates |
| Presentation | Container / Presenter | Feature vs UI + `MatDialog` | Separate confirm modal from logic |
| Presentation | Explicit MVVM | Private Facade + `computed()` | Atomic multi-control trade panels |
