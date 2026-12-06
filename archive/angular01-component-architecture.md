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

## Architecture Evolution Across Three Models

Whether Angular follows **MVC** (**M**odel-**V**iew-**C**ontroller) or MVVM
depends on the framework generation because server-side MVC, legacy AngularJS
(v1.x), and modern Angular (v2+) organize application layers differently. Each
model is illustrated below using the same `PositionBasket` screen.

### Java Spring MVC -- MVC Example

Traditional **Java Spring MVC**, which applies a ***server front-controller
pipeline***, splits an application horizontally across request routing,
controllers, services, and server-rendered views. Every page interaction sends
an HTTP request to `DispatcherServlet`, which delegates horizontally through
one controller and returns rendered HTML to the browser.

```mermaid
flowchart TB
    browser([Browser])

    subgraph springApp["spring-mvc-app"]
        subgraph ctrlLayer["ControllerLayer"]
            dispatcher[DispatcherServlet]
            ctrl[BasketController]
        end

        subgraph viewLayer["ViewLayer"]
            viewRes[ViewResolver]
            tpl[baskets.html]
        end

        subgraph modelLayer["ModelLayer"]
            svc[BasketService]
            model[PositionBasket]
        end
    end

    db[(PostgreSQL)]

    browser -->|"1. HTTP GET /baskets"| dispatcher
    dispatcher -->|"2. route request"| ctrl
    ctrl -->|"3. load baskets"| svc
    svc -->|"4. SQL SELECT"| db
    svc -->|"5. map rows"| model
    ctrl -->|"6. pass Model and view"| viewRes
    viewRes -->|"7. bind Model"| tpl
    tpl -->|"8. HTTP 200 full HTML"| browser

    classDef process   fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef klass     fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef database  fill:#FAF5FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    class browser process;
    class dispatcher,ctrl,svc,viewRes component;
    class tpl,model klass;
    class db database;
    style springApp fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style ctrlLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style viewLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style modelLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
```

> [!NOTE]
> **Flow summary (1-way server round trip).** Data moves one way from server
> `ModelLayer` into `ViewLayer` HTML on each request. No live client binding
> exists, so every state change triggers a new HTTP round trip (steps 1 to 8).

### Legacy AngularJS -- MVW Example

Legacy AngularJS (v1.x) moved rendering into the browser using controllers and
shared `$scope` objects. Because two-way binding made `$scope` act like a
ViewModel, AngularJS was officially labeled **MVW**
(**M**odel-**V**iew-**W**hatever) by project lead Igor Minar to end naming
arguments. A dirty-checking digest loop continuously compared `$scope` values
against the **DOM** (**D**ocument **O**bject **M**odel), which led to tight
coupling as screens grew.

```mermaid
flowchart TB
    user([User])

    subgraph ng1["angularjs-app"]
        subgraph viewLayer["ViewLayer"]
            dom[ng-controller DOM]
        end

        subgraph whateverLayer["WhateverLayer"]
            scope[$scope]
            digest([Digest Loop])
            ctrl[BasketCtrl]
        end

        subgraph modelLayer["ModelLayer"]
            httpSvc[$http Service]
            data[BasketData]
        end
    end

    api[[Spring REST API]]

    user -->|"DOM input or click"| dom
    dom -.->|"[2-way up] write ng-model"| scope
    scope -.->|"[2-way check] dirty check"| digest
    digest -.->|"[2-way down] sync DOM"| dom
    ctrl -->|"bind data and handlers"| scope
    ctrl -->|"load baskets"| httpSvc
    httpSvc -->|"populate data"| data
    httpSvc -.->|"REST GET /api/baskets"| api

    classDef process   fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef klass     fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef saas      fill:#F1F5F9,stroke:#64748B,stroke-width:2px,color:#111;
    class user,digest process;
    class ctrl,httpSvc component;
    class dom,scope,data klass;
    class api saas;
    style ng1 fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style viewLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style whateverLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style modelLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
```

> [!NOTE]
> **Flow summary (2-way binding loop).** `ViewLayer` edits mutate `$scope`
> directly via `ng-model` (`[2-way up]`), and `Digest Loop` writes `$scope`
> changes back into `ViewLayer` (`[2-way down]`). Because mutations travel in
> both directions on shared `$scope`, tracing state owners gets harder at scale.

### Modern Angular -- CBA Example

Modern Angular (v2+ to current) removed controllers and `$scope` completely and
adopted **CBA** (**C**omponent-**B**ased **A**rchitecture), which uses
***nested UI blocks*** split vertically into self-contained component units
backed by shared services. At the application level, the UI forms a component
tree, while each individual component works like MVVM inside.

- Each TypeScript **Component Class**, which acts as a ***local state
  handler***, stores UI state and click handlers for one visual block.
- Each HTML **Template**, which forms a ***declarative UI view***, renders the
  DOM automatically from class state.
- Shared state, FSM rules, and Spring Boot HTTP calls live in singleton
  **Services**, which hold ***shared business logic***, registered via
  `@Injectable({ providedIn: 'root' })` (or Angular v22+ `@Service()`), never
  bare `@Injectable()` without a provider.

```mermaid
flowchart TB
    user([User])

    subgraph ngApp["angular-app"]
        subgraph compTree["ComponentTree"]
            subgraph parentComp["ParentComponent"]
                pageHtml[TradePage.html]
                pageTs[TradePage.ts]
            end

            subgraph childCompA["ChildComponentA"]
                listHtml[BasketList.html]
                listTs[BasketList.ts]
            end

            subgraph childCompB["ChildComponentB"]
                tierHtml[TierSelector.html]
                tierTs[TierSelector.ts]
            end
        end

        subgraph svcLayer["ServiceLayer"]
            svc[BasketService]
        end
    end

    api[[Spring REST API]]

    user -->|"[1-way up] DOM click"| pageHtml
    pageHtml -->|"[1-way up] call handler"| pageTs
    pageTs -.->|"[1-way down] bind view"| pageHtml
    pageTs -.->|"[1-way down] input baskets"| listTs
    listTs -.->|"[1-way down] bind view"| listHtml
    pageTs -.->|"[1-way down] input activeTier"| tierTs
    tierTs -.->|"[1-way down] bind view"| tierHtml
    tierTs -.->|"[1-way up] output selectTier"| pageTs
    pageTs -->|"[1-way up] call updateTier"| svc
    svc -.->|"[1-way down] read signal"| pageTs
    svc -.->|"REST POST /api/orders"| api

    classDef process   fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef klass     fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef saas      fill:#F1F5F9,stroke:#64748B,stroke-width:2px,color:#111;
    class user process;
    class svc component;
    class pageTs,pageHtml,listTs,listHtml,tierTs,tierHtml klass;
    class api saas;
    style ngApp fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style compTree fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style parentComp fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style childCompA fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style childCompB fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style svcLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
```

> [!NOTE]
> **Flow summary (1-way data down and events up).** State flows strictly one
> way downward (`ServiceLayer` -> `ParentComponent` -> child `input()` ->
> `.html`), while user actions travel one way upward (`.html` -> child
> `output()` -> `ParentComponent` -> `ServiceLayer`). Two-way binding via
> `model()` is opt-in only for custom form controls.

The table below compares Java Spring MVC, legacy AngularJS, and modern Angular.

| Framework | Official Structure | Core Building Blocks | Update Style |
| --- | --- | --- | --- |
| Java Spring MVC | Horizontal server layers | `DispatcherServlet`, `@Controller`, View | Server-rendered HTML |
| Legacy AngularJS (v1.x) | MVW (MVC / MVVM mix) | Controllers and `$scope` | Two-way digest loops |
| Modern Angular (v2+) | CBA (component tree) | Components and Services | Reactive data binding |

## Reactive Composition and Data Boundaries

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
> ([Spring MVC DispatcherServlet](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html),
> [Angular Inputs](https://angular.dev/guide/components/inputs),
> [Angular Outputs](https://angular.dev/guide/components/outputs)).
