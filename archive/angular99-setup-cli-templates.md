# Angular Workspace Setup, Scaffolding, and Component Anatomy

Angular workspace tooling is designed around reproducible local dependencies
and automated code generation rather than global tools or hand-written
boilerplate. Separating local package management, **CLI** (**C**ommand-**L**ine
**I**nterface) schematics, standalone dependency scope, and component file
layout gives every project a predictable foundation from day one.

## Local Tooling Versus Global Installation

Modern JavaScript workspaces follow **Reproducible Tooling**, which relies on
***pinned per-repo versions***, so every repository builds with the exact tool
versions recorded in Git instead of depending on whatever happens to be
installed globally on a machine.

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
  - Prefixing commands with `npx` guarantees execution against the repo's exact
    local CLI without global version-mismatch warnings or Windows PowerShell
    execution-policy friction on global shims.
- Hand-writing `package.json` from scratch for Angular is avoided because the
  official initializer generates aligned dependencies, build targets, and
  strict compiler configs automatically.

A clean zero-global Angular workspace is created and operated in three steps.

1. A new workspace is bootstrapped with `npm init @angular@latest` (official
   v22 initializer) or `npx @angular/cli new` (or `npx -p @angular/cli ng new`
   across any npm version).
2. The generated workspace files establish clear architectural boundaries.
   - `package.json` pins `@angular/cli` in `devDependencies` alongside npm
     scripts (`start`, `build`, `watch`, `test`), while `package-lock.json`
     locks exact dependency versions.
   - `angular.json` stores build targets, asset budgets, and default schematic
     options, while `tsconfig.json`, `tsconfig.app.json`, and
     `tsconfig.spec.json` enforce strict TypeScript compilation.
3. All daily commands inside the repo are executed locally via `npx ng <cmd>`
   (resolving `./node_modules/.bin/ng`) or via `npm start`, `npm run build`,
   and `npm test` (using Vitest by default since Angular v21).

```bash
# 1. Zero-global workspace bootstrap (example for Equity Orchestrator)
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

> [!NOTE]
> Verified against official documentation on 2026-12-06
> ([Angular Installation](https://angular.dev/installation),
> [Angular Versions](https://angular.dev/reference/versions),
> [Angular Releases](https://angular.dev/reference/releases),
> [Angular File Structure](https://angular.dev/reference/configs/file-structure)).

## Automated Scaffolding with Angular Schematics

Angular CLI commands run **Schematics**, which are ***syntax-aware code
generators*** operating on the **AST** (**A**bstract **S**yntax **T**ree) of
source and config files rather than plain file copies. Relying on
`npx ng generate` (`npx ng g`) and `npx ng add` instead of creating files by
hand keeps naming, prefixes, strict `.spec.ts` test files, and `angular.json`
wiring uniform across the repository.

- Previewing every command with `--dry-run` (`-d`) first is *recommended* so
  the planned file list and edits are checked before anything is written.
- Setting repo standards once under `schematics` in `angular.json` avoids
  repeating flags on every command (precedence runs schema default, workspace
  `schematics`, project `schematics`, then CLI flags).
  - Keys inside `angular.json` use `camelCase` (`inlineTemplate`,
    `changeDetection`), while CLI flags use `dash-case`.
- Under the **2025 Style Guide**, which sets ***modern file naming*** (default
  in Angular v20-v22), `npx ng g` omits `.component`, `.service`, and
  `.directive` suffixes (`order-panel.ts`, `order-panel.html`,
  `order-panel.scss`, `order-panel.spec.ts`) and uses hyphens for `guard`,
  `interceptor`, `pipe`, `resolver`, and `module` (`auth-guard.ts`).
  - Angular v22 defaults generated components to `OnPush` and services to
    `@Service()` (`--injectable=true` generates `@Injectable`).
  - Classic dotted suffixes (`order-panel.component.ts`) remain opt-in via
    `--file-name-style-guide=2016` at workspace creation.
- **`npx ng add`**, which runs ***package install schematics***, differs
  fundamentally from `npm install`. Whereas `npm install` only downloads a
  library into `node_modules/`, `npx ng add @angular/material` installs
  `@angular/material` and `@angular/cdk` and automatically configures Material
  3 themes, Roboto and Material Symbols fonts in `index.html`, and baseline
  global styles.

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

Common Angular CLI scaffolding commands and their automated outputs are listed
in the table below.

| Command (`npx ng ...`) | Generated Files (2025 Default) | Auto-Wired Side Effects |
| --- | --- | --- |
| `g c features/order-panel` | Folder (`.ts`, `.html`, `.scss`, `.spec.ts`) | Standalone `eo-` selector, `OnPush` |
| `g s services/order-fsm` | Flat `order-fsm.ts` and `.spec.ts` | Root singleton (`@Service` in v22) |
| `g g guards/auth` | `auth-guard.ts` and `.spec.ts` | Functional `CanActivateFn` stub |
| `g interceptor http/auth` | `auth-interceptor.ts` and `.spec.ts` | Functional `HttpInterceptorFn` stub |
| `g p pipes/currency-tier` | `currency-tier-pipe.ts` and `.spec.ts` | Pure standalone `PipeTransform` |
| `g d directives/risk-badge` | `risk-badge.ts` and `.spec.ts` | Standalone attribute directive |
| `g i models/order-state` | `order-state.ts` | Typed TypeScript interface |
| `g environments` | `environment.ts` and `.development.ts` | Adds `fileReplacements` in `angular.json` |
| `g config vitest` | `vitest-base.config.mts` | Registers Vitest runner config |
| `add @angular/material` | Theme stylesheet and font links | Updates `package.json`, `index.html`, styles |

> [!NOTE]
> Verified against official documentation on 2026-12-06
> ([Angular CLI Generate](https://angular.dev/cli/generate),
> [Angular CLI New](https://angular.dev/cli/new),
> [Angular CLI Add](https://angular.dev/cli/add),
> [Angular Workspace Config](https://angular.dev/reference/configs/workspace-config),
> [Material Getting Started](https://material.angular.dev/guide/getting-started)).

## Standalone Scope, File Separation, and Styling Principles

Confusion around `.ts`, `.html`, and `.scss` files happens when two independent
architectural axes are mixed together. Dependency scope (standalone versus
legacy `NgModule`) has zero connection to file layout (separate files versus
inline strings).

### Standalone Components Versus File Separation

A **Standalone Component**, which provides ***module-free dependency
scoping*** (`standalone: true`, default since Angular v19 so the flag is
omitted in modern code), declares its own template imports directly in
`@Component({ imports: [...] })` and boots through `bootstrapApplication()`.
Legacy `@NgModule` declarations remain supported only for older codebases and
require explicit `standalone: false`.

- Standalone architecture controls only how Angular resolves directives, pipes,
  and child components. By default, `npx ng g component` produces a standalone
  component split across separate `.ts`, `.html`, `.scss`/`.css`, and
  `.spec.ts` files (`--inline-template=false` and `--inline-style=false`).
- Separate files (`templateUrl` and `styleUrl`) mirror **MVVM**
  (**M**odel-**V**iew-**V**iew**M**odel) on disk by keeping ViewModel logic
  (`.ts`), declarative View markup (`.html`), styles (`.scss`/`.css`), and
  tests (`.spec.ts`) cleanly isolated for focused Git diffs and full editor
  tooling.
- Separate files carry zero runtime network cost. During **AOT**
  (**A**head-**o**f-**T**ime) compilation, Angular compiles external `.html`
  and `.scss`/`.css` files directly into the component's JavaScript bundle
  (strict budgets warn at `4kB` and error at `8kB` per component stylesheet).
- Setting both `styleUrl` (singular string, v17+) and `styleUrls` (plural
  array) on the same component causes a compile error
  (`COMPONENT_INVALID_STYLE_URLS`).
- The 2025 Style Guide removed the old 2016 3-line inline threshold. Separate
  files remain the default, while inline `template` and `styles`
  (`--inline-template`, `--inline-style`) are reserved for tiny wrapper or icon
  components where switching across three small files hurts clarity.

```mermaid
flowchart LR
    TS["order-panel.ts (ViewModel Logic)"] --> AOT["Angular AOT Compiler"]
    HTML["order-panel.html (Declarative View)"] --> AOT
    SCSS["order-panel.scss (Scoped Styles)"] --> AOT
    AOT -->|"Single lazy-loadable JS module"| Bundle["Compiled Component Bundle"]
```

### View Encapsulation and CSS Versus SCSS

Angular isolates component styles automatically through **View Encapsulation**,
which enforces ***scoped component styles*** so styling rules inside one
component do not leak across the screen.

- `ViewEncapsulation.Emulated` (default) adds generated `_nghost-*` and
  `_ngcontent-*` attributes and rewrites selectors so component styles cannot
  leak outward (global styles can still apply inward, and `::ng-deep` is
  strongly discouraged).
- `ViewEncapsulation.ShadowDom` attaches a native open `ShadowRoot`,
  `ExperimentalIsolatedShadowDom` (v21+) blocks global shared styles from
  entering the shadow tree, and `ViewEncapsulation.None` injects styles
  globally.

Choosing between plain CSS and **SCSS** (**S**assy **C**ascading **S**tyle
**S**heets) depends on whether compile-time Sass features and custom Material
theming are needed.

- Plain CSS has zero preprocessor overhead, and Angular's esbuild builder
  (`@angular/build:application`) handles modern CSS features natively (native
  CSS nesting, custom properties `--var`, `light-dark()`, and reactive
  `[style.--token]="sig()"` bindings).
- SCSS adds compile-time mixins, `@use` partials, and convenient **BEM**
  (**B**lock, **E**lement, **M**odifier) nesting (`&__element`, `&--modifier`).
  SCSS is *required* for custom Angular Material 3 themes using
  `@use '@angular/material' as mat;` where `mat.theme(...)` and
  `mat.theme-overrides(...)` emit system `--mat-sys-*` CSS variables and
  component mixins such as `mat.card-overrides(...)` emit component variables
  (`--mat-card-*`).
- Two clean architectures exist for Equity Orchestrator. Standardizing on
  `--style=scss` workspace-wide is *recommended* when customizing Material
  themes with BEM, whereas keeping plain `.css` in components works cleanly
  when paired with a prebuilt Material 3 CSS theme or one global `.scss` theme
  file exposing `--mat-sys-*` tokens.

Each independent architectural choice for Angular components is summarized in
the decision matrix below.

| Architectural Axis | Modern Default | Alternative | Governing Principle |
| --- | --- | --- | --- |
| Dependency scope | Standalone (`imports`) | `NgModule` (`standalone: false`) | Explicit per-component imports |
| File layout | Separate `.ts`, `.html`, style | Inline `template` / `styles` | File MVVM split, zero AOT cost |
| Style scoping | `ViewEncapsulation.Emulated` | `ShadowDom` or `None` | Outward style leak prevention |
| Stylesheet syntax | Plain `.css` (CLI default) | `.scss` (`--style=scss`) | Native CSS vs Material 3 Sass |

> [!NOTE]
> Verified against official documentation on 2026-12-06
> ([Angular Components](https://angular.dev/guide/components),
> [Angular Component Styling](https://angular.dev/guide/components/styling),
> [Angular Style Guide](https://angular.dev/style-guide),
> [Angular NgModules](https://angular.dev/guide/ngmodules/overview),
> [Material Theming](https://material.angular.dev/guide/theming)).
