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
are two separate frameworks. Each model is illustrated below using the same
`PositionBasket` screen. All three diagrams place the server or data source at
the top and the user or browser at the bottom so data flows downward and
requests or events flow upward. Plain default edges trace 1-way unidirectional
loops, while paired blue (downward) and orange (upward) edges highlight 2-way
binding paths.

### Java Spring MVC -- MVC Example

Traditional MVC splits an app horizontally across one controller and one large
view, updating UI elements manually. In **Java Spring MVC**, which applies a
***server front-controller pipeline***, every page interaction sends an HTTP
request to `DispatcherServlet`, which delegates horizontally through
`BasketController` and `BasketService` before returning server-rendered HTML to
the browser.

```mermaid
flowchart TB
    db[(PostgreSQL)]
    note1@{ shape: tag-rect, label: "1-Way Round Trip (1-11)<br/>Single HTTP request cycle<br/>No client binding" }

    subgraph springApp["spring-mvc-app"]
        subgraph modelLayer["ModelLayer"]
            svc[BasketService]
            model[PositionBasket]
        end

        subgraph ctrlLayer["ControllerLayer"]
            ctrl[BasketController]
            dispatcher[DispatcherServlet]
        end

        subgraph viewLayer["ViewLayer"]
            viewRes[ViewResolver]
            tpl[baskets.html]
        end
    end

    browser([Browser])

    db -->|"5. return rows"| svc
    svc -->|"6. map to Model"| model
    model -->|"7. return Model"| ctrl
    ctrl -->|"8. return ModelAndView"| dispatcher
    dispatcher -->|"9. resolve view"| viewRes
    viewRes -->|"10. bind Model to HTML"| tpl
    tpl -->|"11. HTTP 200 full HTML"| browser

    browser -->|"1. HTTP GET /baskets"| dispatcher
    dispatcher -->|"2. route to handler"| ctrl
    ctrl -->|"3. load baskets"| svc
    svc -->|"4. SQL SELECT"| db
    db -.- note1

    linkStyle 11 stroke:#CA8A04,stroke-width:1px

    classDef process   fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef klass     fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef database  fill:#FAF5FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef note      fill:#FEF9C3,stroke:#CA8A04,stroke-width:1px,color:#111;
    class browser process;
    class dispatcher,ctrl,svc,viewRes component;
    class tpl,model klass;
    class db database;
    class note1 note;
    style springApp fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style modelLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style ctrlLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style viewLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
```

### Legacy AngularJS -- MVW Example

Legacy AngularJS (v1.x) started as MVC with controllers and `$scope` objects.
Because two-way binding made `$scope` act like a ViewModel, project lead Igor
Minar called it **MVW** (**M**odel-**V**iew-**W**hatever) to end naming
arguments. In that 2012 declaration, "Whatever" meant "whatever works for you"
between the Model and the View, realized inside `WhateverLayer` by three
coupled pieces.

- `BasketCtrl` acts like an MVC controller, attaching data and handlers onto
  `$scope`.
- `$scope` acts like an MVVM presentation state bag where `ng-model` writes
  user edits directly upward from the **DOM** (**D**ocument **O**bject
  **M**odel).
- `Digest Loop` continuously dirty-checks `$scope` against the DOM to sync
  changes back down, which led to tight coupling as screens grew.

```mermaid
flowchart TB
    api[[Spring REST API]]
    note2@{ shape: tag-rect, label: "2-Way Binding (1-5)<br/>Blue 1-3 ($scope down)<br/>Orange 4-5 (User up)" }

    subgraph ng1["angularjs-app"]
        subgraph modelLayer["ModelLayer"]
            httpSvc[$http Service]
            data[BasketData]
        end

        subgraph whateverLayer["WhateverLayer"]
            ctrl[BasketCtrl]
            scope[$scope]
            digest([Digest Loop])
        end

        subgraph viewLayer["ViewLayer"]
            dom[ng-controller DOM]
        end
    end

    user([User])

    api -.->|"4. HTTP 200 JSON"| httpSvc
    httpSvc -->|"5. populate model"| data
    data -->|"6. provide BasketData"| ctrl
    ctrl -->|"7. bind data and handlers"| scope
    scope -.->|"1. dirty check"| digest
    digest -.->|"2. sync DOM"| dom
    dom -.->|"3. render view"| user

    user -->|"4. DOM input or click"| dom
    dom -.->|"5. write ng-model"| scope
    scope -->|"1. invoke handler"| ctrl
    ctrl -->|"2. load baskets"| httpSvc
    httpSvc -.->|"3. REST GET /api/baskets"| api
    digest -.- note2

    linkStyle 4,5,6 stroke:#2563EB,color:#1D4ED8,stroke-width:2px
    linkStyle 7,8 stroke:#EA580C,color:#C2410C,stroke-width:2px
    linkStyle 12 stroke:#CA8A04,stroke-width:1px

    classDef process   fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef klass     fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef saas      fill:#F1F5F9,stroke:#64748B,stroke-width:2px,color:#111;
    classDef note      fill:#FEF9C3,stroke:#CA8A04,stroke-width:1px,color:#111;
    class user,digest process;
    class ctrl,httpSvc component;
    class dom,scope,data klass;
    class api saas;
    class note2 note;
    style ng1 fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style modelLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style whateverLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style viewLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
```

### Modern Angular -- CBA Example

Modern Angular (v2+ to current) removed controllers and `$scope` completely.
The full app is built with **CBA** (**C**omponent-**B**ased **A**rchitecture),
which uses ***nested UI blocks*** in a tree, while each individual component
behaves like MVVM inside. Modern Angular splits an app vertically into
self-contained component units backed by shared services.

- Each **Component**, which forms a ***self-contained UI unit***, links its
  behavior, template, CSS selector, and optional styles through the
  `@Component` decorator.
  - Its TypeScript **Component Class**, which acts as a ***local state
    handler***, stores UI state and click handlers for one visual block.
  - Its HTML **Template**, which forms a ***declarative UI view***, renders the
    DOM automatically from class state.
- Shared state, FSM rules, and Spring Boot HTTP calls are placed in singleton
  **Services**, which hold ***shared business logic***, registered via
  `@Injectable({ providedIn: 'root' })` (or Angular v22+ `@Service()`), never
  bare `@Injectable()` without a provider.

The internal MVVM role split follows three rules.

- MVVM defines a three-role separation across Model, ViewModel, and View linked
  by declarative binding rather than two-way binding, so strictly one-way
  components still satisfy the pattern.
- Each component pairs an **implicit ViewModel**, which holds ***component
  presentation logic*** in the TypeScript class, with a View in the HTML
  template, while singleton Services serve as the Model.
- Unlike `@Injectable({ providedIn: 'root' })`, which creates one app-wide
  singleton, a component's `@Component({ providers: [...] })` array registers a
  **component-scoped service**, which shares ***one component lifecycle***.
  Larger apps can optionally extract presentation logic into a component-scoped
  ViewModel service so it can be unit-tested without rendering templates.

In the diagram below, `ParentComponent` and `ChildComponentA` trace Angular's
default one-way flow as a plain `1-12` loop, with state moving downward from
`.ts` to `.html` and events moving upward from `.html` to `.ts`.
`ChildComponentB` shows opt-in two-way binding via `model()` with paired blue
(`1-3`) and orange (`4-6`) edges, scoped to one custom form control without
turning the rest of the tree two-way.

```mermaid
flowchart TB
    api[[Spring REST API]]
    note3a@{ shape: tag-rect, label: "1-Way Default (1-12)<br/>Plain loop across tree<br/>Data down, events up" }
    note3b@{ shape: tag-rect, label: "2-Way model() (1-6)<br/>Blue 1-3 (Parent down)<br/>Orange 4-6 (User up)" }

    subgraph ngApp["angular-app"]
        subgraph svcLayer["ServiceLayer"]
            svc[BasketService]
        end

        subgraph compTree["ComponentTree"]
            subgraph parentComp["ParentComponent"]
                pageTs[TradePage.ts]
                pageHtml[TradePage.html]
            end

            subgraph childCompA["ChildComponentA"]
                listTs[BasketList.ts]
                listHtml[BasketList.html]
            end

            subgraph childCompB["ChildComponentB"]
                tierTs[TierSelector.ts]
                tierHtml[TierSelector.html]
            end
        end
    end

    user([User])

    api -.->|"7. HTTP 200 state"| svc
    svc -.->|"8. read signal"| pageTs
    pageTs -.->|"9. bind template"| pageHtml
    pageHtml -.->|"10. input baskets"| listTs
    listTs -.->|"11. bind view"| listHtml
    listHtml -.->|"12. render UI"| user
    pageHtml -.->|"1. model() down"| tierTs
    tierTs -.->|"2. bind control"| tierHtml
    tierHtml -.->|"3. render control"| user

    user -->|"1. click basket"| listHtml
    listHtml -->|"2. DOM click"| listTs
    listTs -.->|"3. output selectBasket"| pageHtml
    pageHtml -->|"4. call onSelect"| pageTs
    pageTs -->|"5. call selectBasket"| svc
    svc -.->|"6. REST POST /api/orders"| api
    user -->|"4. edit control"| tierHtml
    tierHtml -->|"5. write model()"| tierTs
    tierTs -.->|"6. model() up"| pageHtml
    api -.- note3a
    tierTs -.- note3b

    linkStyle 6,7,8 stroke:#2563EB,color:#1D4ED8,stroke-width:2px
    linkStyle 15,16,17 stroke:#EA580C,color:#C2410C,stroke-width:2px
    linkStyle 18,19 stroke:#CA8A04,stroke-width:1px

    classDef process   fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef klass     fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef saas      fill:#F1F5F9,stroke:#64748B,stroke-width:2px,color:#111;
    classDef note      fill:#FEF9C3,stroke:#CA8A04,stroke-width:1px,color:#111;
    class user process;
    class svc component;
    class pageTs,pageHtml,listTs,listHtml,tierTs,tierHtml klass;
    class api saas;
    class note3a,note3b note;
    style ngApp fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style svcLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style compTree fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style parentComp fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style childCompA fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style childCompB fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
```

> [!NOTE]
> Per the official [Angular Components](https://angular.dev/guide/components)
> guide, Angular defines an application as a tree of components and calls the
> rendered template a component's view without using the labels MVVM or
> ViewModel. By community convention, a component is logically equivalent to an
> implicit ViewModel plus a View, and singleton Services are logically
> equivalent to the Model.

### Horizontal Versus Vertical Separation

Comparing the three models highlights the shift from horizontal app layers to
vertical component slices. The table below compares traditional MVC, legacy
AngularJS, and modern Angular.

| Framework            | Official Structure    | Core Building Blocks           | Update Style                      |
| -------------------- | --------------------- | ------------------------------ | --------------------------------- |
| Traditional MVC      | Horizontal app layers | One controller, one large view | Manual or server-rendered updates |
| AngularJS (v1.x)     | MVW (MVC / MVVM mix)  | Controllers and `$scope`       | Two-way digest loops              |
| Modern Angular (v2+) | CBA (component tree)  | Components and Services        | Reactive data binding             |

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

#### ChildComponentA -- One-Way `input()` and `output()` Example

The single block below groups all files for `ChildComponentA` (`BasketList`)
with templates inlined for compact reading, matching the plain `1-12` loop in
the CBA diagram. Because `input.required()` exposes a read-only `InputSignal`
with no `.set()` method, `BasketList` cannot mutate parent state directly and
must emit an event upward via `output()`.

```ts
// src/app/trade/basket.service.ts (Model)
import { Injectable, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';

export interface PositionBasket {
  id: string;
  name: string;
}

@Injectable({ providedIn: 'root' })
export class BasketService {
  private readonly http = inject(HttpClient);
  private readonly basketsState = signal<PositionBasket[]>([]);
  readonly baskets = this.basketsState.asReadonly();

  selectBasket(id: string): void {
    this.http
      .post<PositionBasket[]>('/api/orders', { basketId: id })  // 6. REST POST
      .subscribe((next) => this.basketsState.set(next));        // 7. HTTP 200
  }
}

// src/app/trade/basket-list.ts (ChildComponentA)
import { Component, input, output } from '@angular/core';
import { PositionBasket } from './basket.service';

@Component({
  selector: 'app-basket-list',
  // 11. bind view -> 12. render UI, 1. click basket up
  template: `
    @for (basket of baskets(); track basket.id) {
      <button type="button" (click)="onPick(basket.id)">
        {{ basket.name }}
      </button>
    }
  `,
})
export class BasketList {
  readonly baskets = input.required<PositionBasket[]>();        // 10. read-only
  readonly selectBasket = output<string>();                     // 3. output up

  protected onPick(id: string): void {
    // Cannot mutate this.baskets (InputSignal has no .set()).
    this.selectBasket.emit(id);                                 // 2 -> 3. emit up
  }
}

// src/app/trade/trade-page.ts (ParentComponent)
import { Component, inject } from '@angular/core';
import { BasketList } from './basket-list';
import { BasketService } from './basket.service';

@Component({
  selector: 'app-trade-page',
  imports: [BasketList],
  // 9. bind template -> 10. input down, 4. output handler up
  template: `
    <app-basket-list
      [baskets]="baskets()"
      (selectBasket)="onSelect($event)"
    />
  `,
})
export class TradePage {
  private readonly basketSvc = inject(BasketService);
  protected readonly baskets = this.basketSvc.baskets;          // 8. read signal

  protected onSelect(id: string): void {
    this.basketSvc.selectBasket(id);                            // 5. call service
  }
}
```

#### ChildComponentB -- Opt-In Two-Way `model()` Example

The single block below groups all files for `ChildComponentB` (`TierSelector`)
with templates inlined for compact reading, matching the blue (`1-3` downward)
and orange (`4-6` upward) edges in the CBA diagram. Because `model.required()`
returns a writable `ModelSignal`, calling `this.activeTier.set(tier)` updates
the child control and propagates the new value back up to `TradePage` through
Angular's automatic `activeTierChange` output bound by `[(activeTier)]`.

```ts
// src/app/trade/tier-selector.ts (ChildComponentB)
import { Component, model } from '@angular/core';

export type AllocationTier = 'CORE' | 'SATELLITE' | 'HEDGE';

@Component({
  selector: 'app-tier-selector',
  // Blue 2-3 (bind and render control), Orange 4 (edit control)
  template: `
    @for (tier of tiers; track tier) {
      <button
        type="button"
        [attr.aria-pressed]="activeTier() === tier"
        (click)="choose(tier)"
      >
        {{ tier }}
      </button>
    }
  `,
})
export class TierSelector {
  // ModelSignal is writable and auto-emits activeTierChange back to parent.
  readonly activeTier = model.required<AllocationTier>();       // Blue 1, Orange 6
  protected readonly tiers: AllocationTier[] = ['CORE', 'SATELLITE', 'HEDGE'];

  protected choose(tier: AllocationTier): void {
    this.activeTier.set(tier);                                  // Orange 5 -> 6
  }
}

// src/app/trade/trade-page.ts (ParentComponent)
import { Component, signal } from '@angular/core';
import { AllocationTier, TierSelector } from './tier-selector';

@Component({
  selector: 'app-trade-page',
  imports: [TierSelector],
  // Blue 1 (model() down) + Orange 6 (model() up via activeTierChange)
  template: `<app-tier-selector [(activeTier)]="activeTier" />`,
})
export class TradePage {
  // WritableSignal shared with ChildComponentB via banana-in-a-box.
  protected readonly activeTier = signal<AllocationTier>('CORE');
}
```

> [!NOTE]
> Per the [Angular Style Guide](https://angular.dev/style-guide), marking
> `input()`, `output()`, and `model()` fields as `readonly` and template-only
> fields as `protected` is *recommended*. Verified against official
> documentation on 2026-12-06
> ([Spring MVC DispatcherServlet](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html),
> [Angular Components](https://angular.dev/guide/components),
> [Angular Inputs](https://angular.dev/guide/components/inputs),
> [Angular Outputs](https://angular.dev/guide/components/outputs)).
