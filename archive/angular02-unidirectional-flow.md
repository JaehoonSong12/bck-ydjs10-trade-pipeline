# Unidirectional Data Flow and Change Detection

**Unidirectional Data Flow**, which enforces ***one-way data flow***, applies
the Flux and Redux cycle so state moves down from services and user actions
move up from templates. Because flow never reverses mid-render, broken renders
and change-detection errors are prevented.

## Downward Data and Upward Event Cycle

State updates and **DOM** (**D**ocument **O**bject **M**odel) events follow
separate paths. Visual components treat domain state as read-only and request
changes instead of editing shared state directly.

1. Data moves down from the **FSM** (**F**inite **S**tate **M**achine), which
   provides ***single-state workflow control***, through a smart container to a
   dumb presenter.
2. Events move up from a presenter's DOM click through a container handler back
   to the FSM.

```mermaid
flowchart LR
    FSM["FSM Service (Source of Truth)"] -->|"State down"| Container["Feature Container (Subscriber)"]
    Container -->|"Data down"| Presenter["UI Presenter (Renderer)"]
    Presenter -->|"DOM event up"| Container
    Container -->|"Action intent up"| FSM
```

## Top-Down Change Detection and NG0100 Prevention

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
