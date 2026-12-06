# Angular Frontend Architecture and Component Basics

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
