# Equity Orchestrator Frontend v1 -- Pure Default Angular

Equity Orchestrator is modeled in Stage 1 using pure out-of-the-box Angular
defaults with minimal extra design patterns. Built with Java (Spring Boot) and
Angular as a personal stock and **ETF** (**E**xchange-**T**raded **F**und)
trading and portfolio management workbench, the domain covers multi-tiered
position sizing (`AllocationTier`), asset grouping (`PositionBasket`), risk
limits (`RiskBucket`), automated strategy execution (`ExecutionRule`),
asynchronous order lifecycle tracking, and event-driven market data pipelines.
Angular's native **CBA** (**C**omponent-**B**ased **A**rchitecture), which uses
***nested UI blocks***, is established here before additional architectural
layers are introduced.

## Version Split and Native Component Model

Whether Angular follows **MVC** (**M**odel-**V**iew-**C**ontroller) or **MVVM**
(**M**odel-**V**iew-**V**iew**M**odel) depends on the major version because
AngularJS (v1.x) and modern Angular (v2+) are two separate frameworks.

- Legacy AngularJS (v1.x) started as MVC with controllers and `$scope` objects.
  Because two-way binding made `$scope` act like a ViewModel, AngularJS was
  officially labeled **MVW** (**M**odel-**V**iew-**W**hatever) by project lead
  Igor Minar to end naming arguments.
- Modern Angular (v2+ to current) removed controllers and `$scope` completely.
  The full app is built as a CBA tree of components, while each individual
  component behaves like MVVM inside through reactive data binding.

### Horizontal Versus Vertical Separation

Traditional MVC splits an app horizontally across one controller and one large
view, updating UI elements manually. Modern Angular splits an app vertically
into self-contained component units backed by shared services.

- Each TypeScript **Component Class**, which acts as a ***local state
  handler***, stores UI state and click handlers for one visual block.
- Each HTML **Template**, which forms a ***declarative UI view***, renders the
  **DOM** (**D**ocument **O**bject **M**odel) automatically from class state.
- Shared data and Spring Boot HTTP calls live in singleton **Services**, which
  hold ***shared business logic***, registered via `@Service()` (Angular v22+,
  `inject()`-only root singleton shorthand, distinct from Java Spring Boot
  `@Service`) or `@Injectable({ providedIn: 'root' })`, never bare
  `@Injectable()` without a provider.

The table below compares traditional MVC, legacy AngularJS, and modern Angular.

| Framework | Official Structure | Core Building Blocks | Update Style |
| --- | --- | --- | --- |
| Traditional MVC | Horizontal app layers | One controller, one large view | Manual view updates |
| AngularJS (v1.x) | MVW (MVC / MVVM mix) | Controllers and `$scope` | Two-way digest loops |
| Modern Angular (v2+) | CBA (component tree) | Components and Services | Reactive data binding |

## Local Workspace Setup and Tooling

Modern JavaScript workspaces follow **Reproducible Tooling**, which relies on
***pinned per-repo versions***, so every repository builds with the exact tool
versions recorded in Git rather than hidden global installs.

- Only the Node.js runtime (which bundles `npm` and `npx`) is *required* on the
  host machine, managed via a version manager such as `nvm` or `fnm` so repos
  do not clash.
  - Angular v22 (Active) requires Node.js `^22.22.3`, `^24.15.0`, or `^26.0.0`
    and TypeScript `6.0`.
  - Angular v21 **LTS** (**L**ong-**T**erm **S**upport) requires Node.js
    `^20.19.0`, `^22.12.0`, or `^24.0.0` and TypeScript `5.9`.
- Installing `@angular/cli` globally (`npm install -g @angular/cli`) is not
  *required*, and a zero-global `npx` workflow is *preferred*.
  - Inside any workspace, even a global `ng` delegates automatically to the
    local `node_modules/@angular/cli` binary (except for `ng new` and bounded
    `ng update`).
  - Running commands through `npx` executes the exact local **CLI**
    (**C**ommand-**L**ine **I**nterface) pinned in `package.json` without
    global version-mismatch warnings or Windows PowerShell `RemoteSigned`
    execution-policy issues on global shims.
- Hand-writing `package.json` from scratch for Angular is avoided because the
  official initializer writes aligned dependencies, build targets, and strict
  compiler configs automatically.

A clean zero-global Angular workspace is created and operated in three steps.

1. A new workspace is bootstrapped with `npm init @angular@latest` (official
   v22 initializer) or `npx @angular/cli new` (or `npx -p @angular/cli ng new`
   across any npm version).
2. Generated control files establish clear project boundaries.
   - `package.json` pins `@angular/cli` in `devDependencies` alongside npm
     scripts (`start`, `build`, `watch`, `test`), while `package-lock.json`
     locks exact dependency versions.
   - `angular.json` stores build targets, asset budgets, and default schematic
     options, while `tsconfig.json`, `tsconfig.app.json`, and
     `tsconfig.spec.json` enforce strict TypeScript compilation.
3. All daily commands inside the repo run locally via `npx ng <cmd>` (resolving
   `./node_modules/.bin/ng`) or via `npm start`, `npm run build`, and
   `npm test` (using Vitest by default since Angular v21).

```bash
# 1. Zero-global workspace bootstrap (example for Equity Orchestrator v1)
npm init @angular@latest equity-orchestrator -- --style=scss --prefix=eo
# Equivalent explicit npx invocation:
npx -p @angular/cli ng new equity-orchestrator --style=scss --prefix=eo

# 2. Local workspace commands (uses pinned ./node_modules/.bin/ng)
cd equity-orchestrator
npx ng version
npm start
npm test
```

The table below compares global CLI installation against the pinned local `npx`
approach.

| Setup Dimension | Global `npm install -g @angular/cli` | Zero-Global Local `package.json` + `npx` |
| --- | --- | --- |
| Machine prerequisite | Node.js plus global `@angular/cli` | Node.js runtime only (`nvm` / `fnm`) |
| Multi-repo isolation | Risks `ng new` version mismatch | Exact CLI version per repo |
| Inside-repo execution | Global shim delegates to local binary | `npx ng` runs local binary directly |
| Windows PowerShell setup | Often needs `RemoteSigned` policy | Works without global bin shims |
| Team reproducibility | Depends on developer machine state | Fully pinned in `package-lock.json` |

## Automated Scaffolding with Angular Schematics

Angular CLI commands run **Schematics**, which are ***syntax-aware code
generators*** operating on the **AST** (**A**bstract **S**yntax **T**ree) of
source and config files rather than plain file copies. Relying on
`npx ng generate` (`npx ng g`) and `npx ng add` instead of creating files by
hand keeps naming, selector prefixes, strict `.spec.ts` tests, and
`angular.json` wiring uniform.

- Previewing every command with `--dry-run` (`-d`) first is *recommended* so
  the planned file list and edits are verified before writing files.
- Setting repo defaults once under `schematics` in `angular.json` avoids
  repeating flags. Precedence runs schema default, workspace `schematics`,
  project `schematics`, then CLI flags, and keys in `angular.json` use
  `camelCase` (`inlineTemplate`, `changeDetection`) while CLI flags use
  `dash-case`.
- Under the **2025 Style Guide**, which sets ***modern file naming*** (default
  in Angular v20-v22), `npx ng g` omits `.component`, `.service`, and
  `.directive` suffixes (`order-panel.ts`, `order-panel.html`,
  `order-panel.scss`, `order-panel.spec.ts`) and uses hyphens for `guard`,
  `interceptor`, `pipe`, `resolver`, and `module` (`auth-guard.ts`).
  - Angular v22 defaults generated components to `OnPush` and services to
    `@Service()` (`--injectable=true` generates `@Injectable`).
  - Classic dotted suffixes (`order-panel.component.ts`) remain opt-in via
    `--file-name-style-guide=2016` at workspace creation, and keeping one
    filename convention per repo is *preferred*.
- **`npx ng add`**, which runs ***package install schematics***, differs from
  `npm install`. Whereas `npm install` only downloads packages into
  `node_modules/`, `npx ng add @angular/material` installs `@angular/material`
  and `@angular/cdk` and automatically sets up Material 3 themes, Roboto and
  Material Symbols fonts in `index.html`, and baseline global styles.

```json
{
  "projects": {
    "equity-orchestrator": {
      "prefix": "eo",
      "schematics": {
        "@schematics/angular:component": {
          "style": "scss",
          "changeDetection": "OnPush"
        }
      }
    }
  }
}
```

Common Angular CLI scaffolding commands and automated outputs are listed in the
table below.

| Command (`npx ng ...`) | Generated Files (2025 Default) | Auto-Wired Side Effects |
| --- | --- | --- |
| `g c order-panel` | Folder (`.ts`, `.html`, `.scss`, `.spec.ts`) | Standalone `eo-` selector, `OnPush` |
| `g s order-api` | Flat `order-api.ts` and `.spec.ts` | Root singleton (`@Service` in v22) |
| `g g guards/auth` | `auth-guard.ts` and `.spec.ts` | Functional `CanActivateFn` stub |
| `g interceptor http/auth` | `auth-interceptor.ts` and `.spec.ts` | Functional `HttpInterceptorFn` stub |
| `g p pipes/currency-tier` | `currency-tier-pipe.ts` and `.spec.ts` | Pure standalone `PipeTransform` |
| `g d directives/risk-badge` | `risk-badge.ts` and `.spec.ts` | Standalone attribute directive |
| `g i models/order-state` | `order-state.ts` | Typed TypeScript interface |
| `g environments` | `environment.ts` and `.development.ts` | Adds `fileReplacements` in `angular.json` |
| `g config vitest` | `vitest-base.config.mts` | Registers Vitest runner config |
| `add @angular/material` | Theme stylesheet and font links | Updates `package.json`, `index.html`, styles |

## Standalone Scope, File Layout, and Styling Principles

Confusion around `.ts`, `.html`, and style files happens when dependency scope
and file layout are mixed together. Those choices are completely independent.

### Standalone Components Versus Separate Files

A **Standalone Component**, which provides ***module-free dependency
scoping*** (`standalone: true`, default since Angular v19 so the flag is
omitted), declares template dependencies directly in
`@Component({ imports: [...] })` and boots through `bootstrapApplication()`.
Legacy `@NgModule` declarations remain supported only for older codebases and
require explicit `standalone: false`.

- Standalone scope controls only dependency resolution. By default,
  `npx ng g component` creates a standalone component split across separate
  `.ts`, `.html`, `.scss`/`.css`, and `.spec.ts` files
  (`--inline-template=false` and `--inline-style=false`).
- Separate files (`templateUrl` and `styleUrl`) mirror MVVM on disk, separating
  logic (`.ts`), markup (`.html`), styles (`.scss`/`.css`), and tests
  (`.spec.ts`) for focused Git diffs and full editor tooling.
- Separate files add zero runtime network requests. During **AOT**
  (**A**head-**o**f-**T**ime) compilation, Angular compiles external `.html`
  and style files into the component's JavaScript bundle (strict default
  budgets warn at `4kB` and error at `8kB` per component stylesheet).
- Setting both `styleUrl` (singular string, v17+) and `styleUrls` (plural
  array) on one component throws a compile error
  (`COMPONENT_INVALID_STYLE_URLS`).
- The 2025 Style Guide removed the old 2016 3-line inline threshold. Separate
  files remain the default, while inline `template` and `styles`
  (`--inline-template`, `--inline-style`) fit tiny wrapper or icon components.

```mermaid
flowchart LR
    TS["order-panel.ts (Component Logic)"] --> AOT["Angular AOT Compiler"]
    HTML["order-panel.html (Declarative View)"] --> AOT
    Style["order-panel.scss (Scoped Styles)"] --> AOT
    AOT -->|"Single lazy-loadable JS module"| Bundle["Compiled Component Bundle"]
```

### View Encapsulation and CSS Versus SCSS

Angular isolates component CSS automatically through **View Encapsulation**,
which enforces ***scoped component styles*** so styling inside one component
does not leak outward.

- `ViewEncapsulation.Emulated` (default) adds generated `_nghost-*` and
  `_ngcontent-*` attributes and rewrites selectors so component rules stay
  local (global styles can still apply inward, and `::ng-deep` is strongly
  discouraged).
- `ViewEncapsulation.ShadowDom` attaches a native open `ShadowRoot`,
  `ExperimentalIsolatedShadowDom` (v21+) blocks global shared styles from
  entering the shadow tree, and `ViewEncapsulation.None` applies styles
  globally.

Choosing between plain CSS and **SCSS** (**S**assy **C**ascading **S**tyle
**S**heets) depends on whether compile-time Sass features and custom Material 3
theming are needed.

- Plain CSS has zero preprocessor overhead, and Angular's esbuild builder
  (`@angular/build:application`) handles modern CSS natively (nesting, `--var`
  custom properties, `light-dark()`, and `[style.--token]="sig()"` bindings).
- SCSS adds mixins, `@use` partials, and **BEM** (**B**lock, **E**lement,
  **M**odifier) nesting (`&__element`, `&--modifier`). SCSS is *required* for
  custom Angular Material 3 themes using `@use '@angular/material' as mat;`,
  where `mat.theme(...)` and `mat.theme-overrides(...)` emit system
  `--mat-sys-*` CSS variables and component mixins such as
  `mat.card-overrides(...)` emit component variables (`--mat-card-*`).
- Standardizing on `--style=scss` workspace-wide is *recommended* when
  customizing Material 3 themes with BEM, whereas plain `.css` works cleanly
  with a prebuilt Material 3 CSS theme or one global `.scss` theme file.

Each independent component axis is summarized in the decision matrix below.

| Architectural Axis | Modern Default | Alternative | Governing Principle |
| --- | --- | --- | --- |
| Dependency scope | Standalone (`imports`) | `NgModule` (`standalone: false`) | Explicit per-component imports |
| File layout | Separate `.ts`, `.html`, style | Inline `template` / `styles` | File MVVM split, zero AOT cost |
| Style scoping | `ViewEncapsulation.Emulated` | `ShadowDom` or `None` | Outward style leak prevention |
| Stylesheet syntax | Plain `.css` (CLI default) | `.scss` (`--style=scss`) | Native CSS vs Material 3 Sass |

## Out-of-the-Box Reactive App Behavior (Angular Essentials)

Without adding any custom architectural layer, modern Angular ships built-in
primitives for reactive state, templates, HTTP, and forms.

- Parent and child components communicate only through input and output
  bindings instead of editing each other directly. Parents pass data down via
  `input()` or `input.required()` (or legacy `@Input()`), children send actions
  up via `output()` (or legacy `@Output()`, never bubbling up the DOM), and
  two-way `model()` inputs are used only for custom form controls needing
  parent-child value sync. Calling `input()`, `output()`, and `model()` only as
  class field initializers is *required* for static compiler detection, and
  marking those fields `readonly` with `protected` template-only members is
  *recommended*.
- Local reactive state uses `signal()`, derived values use `computed()`, and
  dependent writable state that resets when a source changes (such as resetting
  a chosen `AllocationTier` when `PositionBasket` changes) uses
  `linkedSignal()` (stable since v20.0).
- Built-in `@if`, `@for (...; track ...)` (with *mandatory* `track`), `@switch`
  (v17+), and `@let` (v18.1+, stable v19) replace legacy `*ngIf`, `*ngFor`, and
  `[ngSwitch]`/`*ngSwitchCase`/`*ngSwitchDefault` (deprecated v20). Native
  `[class.*]` and `[style.*]` bindings are *preferred* over `NgClass`/`NgStyle`,
  alongside built-in pipes (`CurrencyPipe`, `DatePipe`, `PercentPipe`).
- `HttpClient` is globally provided by default since Angular v21 (zero
  `app.config.ts` wiring needed until interceptors are added), and
  `FetchBackend` became the default transport (deprecating `withFetch()`) in
  Angular v22.
  - Read queries (`GET`) use `httpResource()` or `resource()` (stable since
    v22.0, experimental in v21) guarded with `@if (res.hasValue())` (reading
    `value()` in an error state throws), or `HttpClient.get()` plus `toSignal()`
    when targeting v21 stable APIs.
  - Write mutations (`POST`, `PUT`, `DELETE`) use `HttpClient` directly, never
    `httpResource()` or `resource()`.
- **Signal Forms**, which provide ***signal-backed form state***
  (`@angular/forms/signals`, stable since v22.0), bind a writable signal
  through `form()`, `[formField]`, `[formRoot]`, and `submit()` with
  centralized schema validators. On Angular v21 LTS, Template-driven Forms
  (`[(ngModel)]`) or Reactive Forms (`FormGroup`, `FormControl`) are the stable
  baseline (under zoneless change detection, imperative Reactive Form methods
  such as `setValue`, `patchValue`, and `FormArray.push` need signals or
  `ChangeDetectorRef.markForCheck()`).

```typescript
// Pure default Stage 1 component -- zero extra pattern layers (Angular v22)
import { CurrencyPipe } from '@angular/common';
import { HttpClient, httpResource } from '@angular/common/http';
import {
  Component,
  DestroyRef,
  computed,
  inject,
  linkedSignal,
  signal,
} from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

interface BasketSummary {
  id: string;
  symbol: string;
  notionalUsd: number;
  tiers: string[];
}

@Component({
  selector: 'eo-trade-ticket',
  imports: [CurrencyPipe],
  template: `
    @if (baskets.isLoading()) {
      <p>Loading PositionBaskets...</p>
    } @else if (baskets.error()) {
      <p role="alert">Unable to load PositionBaskets.</p>
    } @else if (baskets.hasValue()) {
      @for (b of baskets.value(); track b.id) {
        <button type="button" (click)="selectedBasketId.set(b.id)">
          {{ b.symbol }} ({{ b.notionalUsd | currency }})
        </button>
      }
      @if (activeBasket(); as basket) {
        @for (tier of basket.tiers; track tier) {
          <button type="button" (click)="selectedTier.set(tier)">
            {{ tier }}
          </button>
        }
      }
      <p>Selected AllocationTier: {{ selectedTier() }}</p>
      <button
        type="button"
        [disabled]="!activeBasket() || isSubmitting()"
        (click)="submit()">
        Submit ExecutionRule
      </button>
      @if (errorText()) {
        <p role="alert">{{ errorText() }}</p>
      }
    }
  `,
})
export class TradeTicket {
  private readonly http = inject(HttpClient);
  private readonly destroyRef = inject(DestroyRef);

  protected readonly baskets = httpResource<BasketSummary[]>(
    () => '/api/baskets',
  );
  protected readonly selectedBasketId = signal<string | null>(null);
  protected readonly isSubmitting = signal(false);
  protected readonly errorText = signal<string | null>(null);

  protected readonly activeBasket = computed(() => {
    if (!this.baskets.hasValue()) {
      return null;
    }
    return (
      this.baskets.value().find((b) => b.id === this.selectedBasketId()) ?? null
    );
  });

  // Resets automatically to the first tier whenever activeBasket changes
  protected readonly selectedTier = linkedSignal(
    () => this.activeBasket()?.tiers[0] ?? 'TIER_1',
  );

  protected submit(): void {
    const basket = this.activeBasket();
    if (!basket || this.isSubmitting()) {
      return;
    }
    this.isSubmitting.set(true);
    this.errorText.set(null);
    this.http
      .post('/api/orders', { basketId: basket.id, tier: this.selectedTier() })
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe({
        next: () => this.isSubmitting.set(false),
        error: () => {
          this.isSubmitting.set(false);
          this.errorText.set('Order submission failed.');
        },
      });
  }
}
```

## Limits of Stage 1 (Motivation for Stage 2)

Keeping everything in flat default components works well for small views and
prototypes, but four real-world friction points appear as Equity Orchestrator
grows.

- Components mix HTTP calls, response parsing, and visual markup in one class,
  making views hard to reuse or test in isolation.
- `HttpClient.get<T>()` and raw `httpResource<T>()` without runtime parsing
  trust backend JSON blindly as unchecked compile-time assertions.
- Cross-cutting concerns such as auth headers, route access checks, and modal
  dialogs get duplicated across screens.
- Independent booleans (`isSubmitting`, `errorText`) and direct subscriptions
  begin creating edge-case bugs without clear unidirectional ownership.

> [!NOTE]
> Verified against official documentation on 2026-12-06
> ([Angular Essentials](https://angular.dev/essentials),
> [Angular Installation](https://angular.dev/installation),
> [Angular Versions](https://angular.dev/reference/versions),
> [Angular Releases](https://angular.dev/reference/releases),
> [Angular File Structure](https://angular.dev/reference/configs/file-structure),
> [Angular Workspace Config](https://angular.dev/reference/configs/workspace-config),
> [Angular CLI New](https://angular.dev/cli/new),
> [Angular CLI Generate](https://angular.dev/cli/generate),
> [Angular CLI Add](https://angular.dev/cli/add),
> [Angular Components](https://angular.dev/guide/components),
> [Angular Inputs](https://angular.dev/guide/components/inputs),
> [Angular Outputs](https://angular.dev/guide/components/outputs),
> [Angular NgModules](https://angular.dev/guide/ngmodules/overview),
> [Angular Styling](https://angular.dev/guide/components/styling),
> [Angular Style Guide](https://angular.dev/style-guide),
> [Angular linkedSignal](https://angular.dev/guide/signals/linked-signal),
> [Angular httpResource](https://angular.dev/guide/http/http-resource),
> [Angular Signal Forms](https://angular.dev/guide/forms/signals/overview),
> [Material Getting Started](https://material.angular.dev/guide/getting-started),
> [Material Theming](https://material.angular.dev/guide/theming)).
