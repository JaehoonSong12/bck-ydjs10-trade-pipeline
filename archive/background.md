# UI and Application Architecture Patterns

User-interface architectures differ along four concrete engineering axes rather
than simple historical preference. Those axes are which layer acts as the first
point of contact for user input, which layers hold compile-time references to
one another, how state changes propagate to the display, and how easily logic
runs under automated tests without a live screen. Screen-level presentation
patterns branched from **MVC** (**M**odel-**V**iew-**C**ontroller) into **MVP**
(**M**odel-**V**iew-**P**resenter) and **MVVM**
(**M**odel-**V**iew-**V**iew**M**odel). Modern client stacks then separated
**CBA** (**C**omponent-**B**ased **A**rchitecture) from **UDF**
(**U**nidirectional **D**ata **F**low) state management, while specialized
runtimes and system-wide architectures composed these lower-level abstractions
into strict dependency boundaries.

Each section below builds directly on the abstractions introduced earlier using
the same `PositionBasket` screen. Plain default edges trace 1-way
unidirectional loops, while paired blue (downward) and orange (upward) edges
appear exclusively on 2-way binding paths.

## The MV* Presentation Family

Every presentation triad separates domain data, visual output, and interaction
coordination. The three MV* variants diverge primarily on whether the
Controller or the View receives user input first, whether the Model and View
stay horizontally isolated, and whether updates travel by server HTML render,
imperative interface calls, or declarative observers.

```mermaid
flowchart TB
    subgraph mvFamily["MV* Presentation Family"]
        mvc["MVC (Core Triad)"]
        webMvc["Server Web MVC<br/>(Java Spring MVC)"]
        mvp["MVP<br/>(Passive View / GWT)"]
        presModel["Presentation Model"]
        mvvm["MVVM<br/>(WPF / .NET)"]
    end

    subgraph udfFamily["Unidirectional State Shift"]
        flux["Flux"]
        redux["Redux Toolkit (React)"]
    end

    mvc -->|"server front controller"| webMvc
    mvc -->|"view contract for testing"| mvp
    mvc -->|"UI-independent state"| presModel
    presModel -->|"declarative data binding"| mvvm
    flux -->|"single immutable store"| redux

    classDef klass fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    class mvc,webMvc,mvp,presModel,mvvm klass;
    class flux,redux component;
    style mvFamily fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style udfFamily fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
```

### MVC -- Java Spring MVC

In server-side MVC, the **Controller** is the very first point of contact for
every user interaction, while **Model** and **View** stand in a horizontal
separation with zero direct references between them. In **Java Spring MVC**, a
**Front Controller**, which serves as a ***single request router***
(`DispatcherServlet`), intercepts every incoming HTTP request, coordinates the
horizontal layers, and returns the completed HTML document to the browser.

- `ControllerLayer` (`DispatcherServlet` and `BasketController`) acts as the
  sole entry point for `Browser`, dispatching requests to `ModelLayer` and
  handing the resulting `ModelAndView` to `ViewLayer`.
- `ModelLayer` (`BasketService` and `PositionBasket`) encapsulates ***domain
  state and rules***, querying `PostgreSQL` and hydrating domain objects
  without knowing how HTML templates render them.
- `ViewLayer` (`ViewResolver` and `baskets.html`) performs ***server-side HTML
  rendering*** from model attributes passed by `ControllerLayer`, returning
  rendered HTML back through `DispatcherServlet` to `Browser`.

```mermaid
flowchart TB
    subgraph springApp["spring-mvc-app"]
        subgraph mvBand[" "]
            subgraph viewLayer["ViewLayer"]
                viewRes[ViewResolver]
                tpl[baskets.html]
            end

            subgraph modelLayer["ModelLayer"]
                svc[BasketService]
                model[PositionBasket]
            end
        end

        subgraph ctrlLayer["ControllerLayer"]
            ctrl[BasketController]
            dispatcher[DispatcherServlet]
        end
    end

    subgraph ioBand[" "]
        browser([Browser])
        db[(PostgreSQL)]
    end

    svc -->|"4. SQL SELECT"| db
    svc -->|"6. map to Model"| model
    model -->|"7. return Model"| ctrl
    ctrl -->|"8. return ModelAndView"| dispatcher
    viewRes -->|"10. bind Model to HTML"| tpl
    tpl -->|"11. rendered HTML"| dispatcher
    dispatcher -->|"12. HTTP 200 full HTML"| browser

    db -->|"5. return rows"| svc
    ctrl -->|"3. load baskets"| svc
    dispatcher -->|"2. route to handler"| ctrl
    dispatcher -->|"9. resolve view"| viewRes
    browser -->|"1. HTTP GET /baskets"| dispatcher

    classDef process   fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef klass     fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef database  fill:#FAF5FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    class browser process;
    class dispatcher,ctrl,svc,viewRes component;
    class tpl,model klass;
    class db database;
    style mvBand fill:transparent,stroke:none,stroke-width:0px
    style ioBand fill:transparent,stroke:none,stroke-width:0px
    style springApp fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style modelLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style viewLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style ctrlLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
```

```java
// src/main/java/trade/PositionBasket.java (ModelLayer)
public record PositionBasket(String id, String name) {}

// src/main/java/trade/BasketController.java (ControllerLayer -- first contact)
@Controller
public class BasketController {
    private final BasketService basketService;

    public BasketController(BasketService basketService) {
        this.basketService = basketService;
    }

    @GetMapping("/baskets")                                     // 1 -> 2. route
    public String listBaskets(Model model) {
        model.addAttribute("baskets", basketService.findActive()); // 3 -> 7
        return "baskets";                                       // 8 -> 12. view
    }
}

// src/main/resources/templates/baskets.html (ViewLayer -- no Model reference)
// <ul>
//   <li th:each="basket : ${baskets}" th:text="${basket.name}"></li>
// </ul>
```

Because each HTTP request produces a stateless server-rendered response with no
persistent client widget graph, server-side MVC stays clean and testable. When
applied to rich stateful desktop or browser UIs, however, native widgets hold
mutable state directly and tend to couple to both the Controller and the Model,
preventing automated unit tests from running without a live UI runtime.

> [!NOTE]
> Classic 1979 desktop Smalltalk MVC also routed input through the Controller
> first, yet allowed the View to observe the Model directly via Observer
> callbacks. Server-side frameworks such as Java Spring Web MVC, ASP.NET Core
> MVC, and Ruby on Rails keep Model and View strictly separated across a single
> request-response cycle. Django uses the same server triad under **MTV**
> (**M**odel-**T**emplate-**V**iew) naming.

### MVP -- Google Web Toolkit (GWT)

MVP resolves MVC's rich-client testability bottleneck by shifting the first
point of contact from the Controller to the **View** while severing all links
between View and Model. In the **Passive View** variant, the View is stripped
down to a ***zero-logic widget shell*** hidden behind an explicit **View
Contract**, which defines a ***plain interface boundary***, and coordinated by
a **Presenter**, which acts as an ***imperative UI mediator***.

- `ViewLayer` (`BasketViewImpl`) is the first point of contact for `User`
  clicks, forwarding raw events immediately to `BasketPresenter` without
  reading or mutating `ModelLayer`.
- `PresenterLayer` (`BasketPresenter`) holds a compile-time reference to the
  `BasketView` interface (never concrete widgets) and to `BasketRepo`, allowing
  a 1-to-1 imperative bidirectional loop where the Presenter queries data and
  explicitly invokes `setLoading` and `showBaskets`.
- Unit tests substitute a fake `BasketView` implementation so the Presenter
  executes inside a plain **JRE** (**J**ava **R**untime **E**nvironment)
  without launching a browser, the architecture popularized by **GWT**
  (**G**oogle **W**eb **T**oolkit).

```mermaid
flowchart TB
    subgraph gwtApp["gwt-mvp-app"]
        subgraph modelLayer["ModelLayer"]
            repo[BasketRepo]
        end

        subgraph presenterLayer["PresenterLayer"]
            presenter[BasketPresenter]
        end

        subgraph viewLayer["ViewLayer"]
            contract["<<interface>><br/>BasketView"]
            viewImpl[BasketViewImpl]
        end
    end

    user([User])

    repo -->|"4. return names"| presenter
    presenter -->|"5. showBaskets / setLoading"| contract
    contract -.->|"6. update widgets"| viewImpl
    viewImpl -.->|"7. render UI"| user

    user -->|"1. click Load"| viewImpl
    viewImpl -->|"2. onLoadClicked()"| presenter
    presenter -->|"3. findActiveNames()"| repo

    classDef process   fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef klass     fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    class user process;
    class presenter,repo component;
    class contract,viewImpl klass;
    style gwtApp fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style modelLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style presenterLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style viewLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
```

```java
// src/trade/BasketView.java (ViewLayer -- Passive View Contract)
public interface BasketView {
    void setLoading(boolean loading);
    void showBaskets(List<String> names);
}

// src/trade/BasketPresenter.java (PresenterLayer -- imperative commands)
public class BasketPresenter {
    private final BasketView view;
    private final BasketRepo repo;

    public BasketPresenter(BasketView view, BasketRepo repo) {
        this.view = view;
        this.repo = repo;
    }

    public void onLoadClicked() {                               // 2. handle click
        view.setLoading(true);                                  // 5. command View
        List<String> names = repo.findActiveNames();            // 3 -> 4. Model
        view.showBaskets(names);                                // 5. command View
        view.setLoading(false);
    }
}

// src/trade/BasketViewImpl.java (ViewLayer -- first contact for User)
public class BasketViewImpl extends Composite implements BasketView {
    // 1. click -> presenter.onLoadClicked()
    public void setLoading(boolean loading) { spinner.setVisible(loading); } // 6
    public void showBaskets(List<String> names) { listBox.setItems(names); } // 6
}
```

Passive View makes Presenter logic completely testable without UI widgets, yet
its imperative command style introduces linear boilerplate. Every loading
spinner, validation message, or disabled button requires another interface
method on `BasketView` and explicit imperative calls inside `BasketPresenter`,
and the 1-to-1 View-Presenter coupling limits sharing one Presenter across
multiple views.

> [!NOTE]
> Martin Fowler divided MVP into Passive View (shown above) and Supervising
> Controller, where the view retains simple data binding while the Presenter
> coordinates complex interactions. GWT recommended MVP as optional best
> practice rather than mandating a required View base class.

### MVVM -- WPF (.NET)

MVVM eliminates MVP's View Contract boilerplate by introducing a framework
**Binding Engine**, which supplies ***system-level observer sync***. As in MVP,
the **View** remains the first point of contact for user input, yet the
compile-time dependency graph becomes strictly one-way (`View -> ViewModel ->
Model`). The **ViewModel**, which holds ***observable presentation state***,
never holds a reference to any View or View interface, allowing one ViewModel
to drive multiple Views simultaneously. **WPF** (**W**indows **P**resentation
**F**oundation) formalized this architecture over **XAML** (**E**xtensible
**A**pplication **M**arkup **L**anguage).

- `ViewLayer` (`BasketView.xaml`) receives user actions first, invoking
  bindable `ICommand` handlers (`SelectBasketCommand`) for button clicks or
  writing directly to properties via `TwoWay` binding on editable controls.
- `ViewModelLayer` (`BasketViewModel`) updates `ModelLayer` and emits
  `INotifyPropertyChanged` notifications without knowing which visual controls
  are bound.
- `BindingEngine` observes `PropertyChanged` events and updates bound controls
  automatically, using plain one-way sync (`OneWay`) for read-only displays and
  paired two-way sync (`TwoWay`, shown in blue `1-2` down and orange `3-5` up)
  only for editable inputs such as `TextBox`.

```mermaid
flowchart TB
    subgraph wpfApp["wpf-mvvm-app"]
        subgraph modelLayer["ModelLayer"]
            repo[BasketRepo]
        end

        subgraph vmLayer["ViewModelLayer"]
            vm[BasketViewModel]
        end

        subgraph bindingLayer["BindingEngine"]
            engine([WPF Binding Engine])
        end

        subgraph viewLayer["ViewLayer"]
            display["TextBlock (OneWay)"]
            inputBox["TextBox (TwoWay)"]
            btn["Button (ICommand)"]
        end
    end

    user([User])

    repo -->|"4. return domain state"| vm
    vm -.->|"5. PropertyChanged"| engine
    engine -.->|"6. OneWay sync"| display
    display -.->|"7. render display"| user
    engine -.->|"1. TwoWay down"| inputBox
    inputBox -.->|"2. render input"| user

    user -->|"1. click Pick Hedge"| btn
    btn -->|"2. SelectBasketCommand"| vm
    vm -->|"3. saveSelection()"| repo
    user -->|"3. type basket name"| inputBox
    inputBox -.->|"4. TwoWay up write"| engine
    engine -.->|"5. write SelectedBasket"| vm

    linkStyle 4,5 stroke:#2563EB,color:#1D4ED8,stroke-width:2px
    linkStyle 9,10,11 stroke:#EA580C,color:#C2410C,stroke-width:2px

    classDef process   fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef klass     fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    class user,engine process;
    class repo,vm component;
    class display,inputBox,btn klass;
    style wpfApp fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style modelLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style vmLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style bindingLayer fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    style viewLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
```

```csharp
// ViewModels/BasketViewModel.cs (ViewModelLayer -- zero View reference)
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;

public partial class BasketViewModel : ObservableObject
{
    [ObservableProperty]
    private string _selectedBasket = "CORE";                    // 5. notifies engine

    [RelayCommand]
    private void SelectBasket(string name)                      // 2. ICommand target
    {
        SelectedBasket = name;                                  // triggers PropertyChanged
    }
}

// Views/BasketView.xaml (ViewLayer -- first contact for User)
// <StackPanel>
//   <!-- Plain 6 -> 7: OneWay display -->
//   <TextBlock Text="{Binding SelectedBasket, Mode=OneWay}" />
//   <!-- Blue 1-2 down, Orange 3-5 up: TwoWay editable input -->
//   <TextBox Text="{Binding SelectedBasket, Mode=TwoWay}" />
//   <!-- Plain 1 -> 2: ICommand event -->
//   <Button Content="Pick Hedge"
//           Command="{Binding SelectBasketCommand}"
//           CommandParameter="HEDGE" />
// </StackPanel>
```

Because `BasketViewModel` holds no View reference, both manual contracts and
1-to-1 View coupling vanish. When large screens attach unconstrained `TwoWay`
bindings across shared mutable ViewModels, however, edits in one control can
mutate state that cascades into other bound controls, creating re-entrant
update loops whose mutation owner is hard to trace.

> [!NOTE]
> MVVM specialized Martin Fowler's Presentation Model (from Smalltalk's
> Application Model) rather than descending directly from MVP, and it does not
> require two-way binding everywhere (WPF defaults most properties to `OneWay`
> and editable form controls to `TwoWay`). `CommunityToolkit.Mvvm` is
> Microsoft's active successor to the archived MVVM Light Toolkit.

## Component UI and Unidirectional State Management

Once web and mobile toolkits decomposed screens into nested UI trees instead of
monolithic templates, two orthogonal engineering problems separated clearly. UI
architecture governs how visual blocks compose into a hierarchy, whereas state
management architecture governs how shared data propagates across isolated
branches without bidirectional mutation cascades.

### Component-Based Architecture and Prop Drilling

CBA replaces single-screen horizontal layers with vertical **Components**,
which form ***isolated UI blocks*** encapsulating markup, styles, and local
state inside a nested component tree. Under declarative rendering, each UI
subtree acts as a pure projection of its inputs and state (`UI = f(state)`), so
re-rendering reconciles the visual tree automatically.

Component isolation preserves local ownership, yet sharing data across distant
branches creates **prop drilling**, which forces ***intermediate parameter
forwarding***.

- When `BasketList` renders inside the main trading pane and `HeaderBadge`
  renders inside the top navigation bar, neither sibling holds a direct
  reference to the other.
- Updating `HeaderBadge` from a click inside `BasketList` requires lifting
  `selectedId` to a shared root ancestor and passing props through every
  intermediate container that does not consume `selectedId`.
- Changing the shape of `selectedId` then forces edits across every relay
  component along the tree path.

Declarative rendering does not eliminate screen-level state holders across all
ecosystems. React mitigates shallow chains with component composition and
Context before introducing external stores, Jetpack Compose pairs declarative
composables with Android `ViewModel` and `StateFlow`, Angular pairs component
classes with injectable Services and Signals, and SwiftUI manages observable
state through `@Observable` models.

### Flux and Redux (Unidirectional Data Flow) -- Redux Toolkit (React)

Flux and Redux resolve both cascading two-way mutations and prop drilling by
extracting shared state into a centralized **Store**, which manages
***immutable state snapshots*** updated strictly along a one-way cycle. The
rendered Component remains the first point of contact for user clicks, yet no
component mutates shared state directly or references sibling components.

- `BasketList` dispatches a serializable **Action**, which describes ***a user
  intent event*** (`{ type: 'basket/selectBasket', payload: 'HEDGE' }`), to the
  Store.
- A pure synchronous **Reducer**, which computes ***immutable state
  transitions***, combines the prior state snapshot with the Action to produce
  a new state object reference (using Immer structural sharing under **RTK**,
  **R**edux **T**ool**k**it).
- Subscribed components such as `HeaderBadge` evaluate memoized **Selectors**
  using fast reference equality (`===`), re-rendering only when their specific
  slice reference changes.

```mermaid
flowchart TB
    subgraph reduxApp["react-redux-app"]
        subgraph storeLayer["StoreLayer"]
            reducer[Pure Reducer]
            state[(Immutable State)]
        end

        subgraph compTree["ComponentTree"]
            listComp[BasketList.tsx]
            badgeComp[HeaderBadge.tsx]
        end
    end

    user([User])

    reducer -->|"3. return new state"| state
    state -.->|"4. notify selector (===)"| badgeComp
    badgeComp -.->|"5. render UI"| user

    user -->|"1. click Select Hedge"| listComp
    listComp -->|"2. dispatch(selectBasket)"| reducer

    classDef process   fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef klass     fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef database  fill:#FAF5FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    class user process;
    class reducer component;
    class listComp,badgeComp klass;
    class state database;
    style reduxApp fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style storeLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style compTree fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
```

```tsx
// src/store/basketSlice.ts (StoreLayer -- Pure Reducer + Immutable State)
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

const basketSlice = createSlice({
  name: 'basket',
  initialState: { selectedId: 'CORE', count: 1 },
  reducers: {
    selectBasket(state, action: PayloadAction<string>) {        // 3. new state
      state.selectedId = action.payload;
      state.count += 1;
    },
  },
});
export const { selectBasket } = basketSlice.actions;

// src/ui/BasketList.tsx (ComponentTree -- first contact, dispatches Action)
import { useDispatch } from 'react-redux';
export function BasketList() {
  const dispatch = useDispatch();
  return (
    <button onClick={() => dispatch(selectBasket('HEDGE'))}>    // 1 -> 2. Action
      Select Hedge
    </button>
  );
}

// src/ui/HeaderBadge.tsx (ComponentTree -- subscribes via reference equality)
import { useSelector } from 'react-redux';
export function HeaderBadge() {
  const selected = useSelector((s: RootState) => s.basket.selectedId); // 4
  return <span>Active {selected}</span>;                               // 5
}
```

Routing every mutation through explicit actions and pure reducers makes state
transitions deterministic and replayable at the expense of extra action and
slice ceremony. When an application needs shared client state without
centralized event logs, lighter stores such as Zustand in React or Pinia in Vue
retain unidirectional state updates with minimal boilerplate.

> [!NOTE]
> Facebook's archived Flux architecture coordinated multiple stores through a
> singleton `Dispatcher`, whereas Redux combined Flux with The Elm Architecture
> into one immutable store. **MVI** (**M**odel-**V**iew-**I**ntent), pioneered
> in Cycle.js ahead of Redux, applies the same UDF cycle via reactive streams
> and remains active on Android through Mavericks, Orbit MVI, and native
> Jetpack Compose with `StateFlow`.

### Hybrid Framework Composition -- Angular with Signals and NgRx

Assuming CBA, MVVM role separation, and UDF stores as distinct abstractions
clarifies how modern frameworks combine them by scope. In Angular, the template
is the first point of contact for user clicks, default bindings run strictly
one way (`[prop]` down and `(event)` up), and two-way `[()]` or `model()`
bindings remain explicit opt-ins for custom form controls.

- Inside one component, the TypeScript class holds local presentation state
  without global store indirection, while the HTML template projects that state
  declaratively.
- Across sibling components, injectable Services and Signals share reactive
  state via **DI** (**D**ependency **I**njection) without prop drilling,
  notifying only templates whose fine-grained signal reads actually changed.
- At enterprise scale, **NgRx** layers structured immutable stores onto the
  same DI graph, offering Signal-native `SignalStore` (`@ngrx/signals`) for
  modular feature state or Redux-inspired `@ngrx/store` with RxJS effects for
  app-wide event streams.

```ts
// src/app/trade/basket.store.ts (DI SignalStore -- immutable patchState)
import { patchState, signalStore, withMethods, withState } from '@ngrx/signals';

export const BasketStore = signalStore(
  { providedIn: 'root' },
  withState({ selectedId: 'CORE' }),
  withMethods((store) => ({
    select(id: string) {
      patchState(store, { selectedId: id }); // atomic signal notification
    },
  }))
);

// src/app/trade/basket-list.ts (Component -- template is first contact)
import { Component, inject } from '@angular/core';
import { BasketStore } from './basket.store';

@Component({
  selector: 'app-basket-list',
  template: `
    <p>Active {{ store.selectedId() }}</p>
    <button type="button" (click)="store.select('HEDGE')">Select Hedge</button>
  `,
})
export class BasketList {
  protected readonly store = inject(BasketStore);
}
```

> [!NOTE]
> Official Angular documentation defines applications as a tree of components
> and Signals without using MVVM or ViewModel labels. By community convention,
> one component is logically equivalent to an implicit ViewModel plus a View,
> and NgRx is inspired by Redux rather than a literal clone.

## Domain-Specific Runtime Compositions

Outside browser **SPA** (**S**ingle-**P**age **A**pplication) frameworks,
specialized runtimes adapt MVP, MVVM, component trees, and signals to enforce
real-time frame budgets or server-hosted UI execution.

### Real-Time Game UI -- Unity (C#)

Game interfaces execute inside a fixed millisecond frame loop shared with
physics and rendering, so uncontrolled per-frame binding checks can create
garbage-collection pressure and frame-rate drops. Unity therefore applies MVP
and bounded MVVM according to UI system capabilities.

- In **uGUI** (used for world-space 3D UI, virtual reality, and shader-heavy
  overlays), no built-in binding engine exists. Teams apply event-driven MVP
  where `Button.onClick` is the first point of contact, the `MonoBehaviour`
  Presenter updates `BasketModel`, and a C# `event Action<string>` triggers an
  imperative `label.text` write only on frames where state actually changes
  (zero per-frame polling).
- In Unity 6 **UI Toolkit**, native runtime data binding (`[CreateProperty]`
  and `VisualElement.dataSource`) enables MVVM, while opt-in
  `IDataSourceViewHashProvider` (version-hashed batching) and
  `INotifyBindablePropertyChanged` (push events) replace default per-frame
  polling on volatile game state.

```csharp
// Scripts/BasketModel.cs (Domain State + Push Event)
public class BasketModel
{
    public event Action<string> BasketChanged;
    public void Select(string name) => BasketChanged?.Invoke(name);
}

// Scripts/BasketPresenter.cs (uGUI Event-Driven MVP -- zero frame polling)
public class BasketPresenter : MonoBehaviour
{
    [SerializeField] private Button hedgeButton;
    [SerializeField] private TMP_Text label;
    private BasketModel _model;

    private void OnEnable()
    {
        hedgeButton.onClick.AddListener(() => _model.Select("HEDGE"));
        _model.BasketChanged += OnBasketChanged;
    }

    private void OnDisable() => _model.BasketChanged -= OnBasketChanged;
    private void OnBasketChanged(string name) => label.text = name;
}
```

### Server-Driven Thin Client -- Vaadin Flow (Java)

Enterprise Java teams can eliminate browser JavaScript state and REST
serialization by hosting the entire UI component tree inside the JVM server.
**Vaadin Flow** implements a **server-driven thin client**, which operates as a
***browser rendering proxy*** backed by standard Web Components.

- A browser Web Component DOM click is the first point of contact, and the thin
  client serializes that event as JSON over HTTP POST to the user's server-side
  `VaadinSession`, which owns one Java `UI` tree per browser tab.
- Server-side `@Route` views compose reusable Java components, validate and
  copy form inputs through buffered `Binder<T>` (or reactive Signals), and call
  backend Application Services directly as in-process Java methods.
- Resulting server component mutations are diffed and pushed back to update the
  browser **DOM** (**D**ocument **O**bject **M**odel), keeping persistence
  strictly behind Application Services and reserving local Presenters only for
  complex views that resist further component decomposition.

```java
// src/main/java/trade/BasketView.java (Server-Side JVM Component Tree)
@Route("baskets")
public class BasketView extends VerticalLayout {
    private final TextField nameField = new TextField("Basket");
    private final Binder<PositionBasket> binder = new Binder<>(PositionBasket.class);

    public BasketView(BasketService service) {
        binder.bind(nameField, PositionBasket::getName, PositionBasket::setName);
        Button save = new Button("Save", e -> {
            PositionBasket basket = new PositionBasket();
            if (binder.writeBeanIfValid(basket)) {
                service.save(basket); // direct in-process service call
            }
        });
        add(nameField, save);
    }
}
```

## Application-Wide System Architectures

At the highest abstraction level, system-wide architectures govern compile-time
dependencies across business policies, use cases, navigation, and delivery
mechanisms. They compose earlier abstractions such as **DIP** (**D**ependency
**I**nversion **P**rinciple), Passive View Presenters, **DTO** (**D**ata
**T**ransfer **O**bject) boundaries, and DI containers inside strict modular
rings.

### Clean Architecture -- Java

Clean Architecture isolates domain rules across four concentric rings
(Entities, Use Cases, Interface Adapters, and Frameworks and Drivers) governed
by the **Dependency Rule**, which mandates ***strictly inward dependencies***.
Inner business code never imports outer UI frameworks, databases, or web
servers, so any delivery mechanism can change independently of core policy.

```mermaid
flowchart TB
    subgraph entitiesRing["Entities Ring"]
        entity[Domain Entity]
    end

    subgraph useCasesRing["Use Cases Ring"]
        inPort[InputBoundary]
        interactor[Use Case Interactor]
        outPort[OutputBoundary]
    end

    subgraph adaptersRing["Interface Adapters Ring"]
        ctrl[Controller]
        presenter[Presenter]
        vm["ViewModel (Formatted DTO)"]
    end

    subgraph frameworksRing["Frameworks and Drivers Ring"]
        view["Humble View (UI / HTML)"]
    end

    entity -->|"3. return domain result"| interactor
    interactor -->|"4. pass OutputData"| outPort
    outPort -->|"5. deliver via DIP"| presenter
    presenter -->|"6. format strings and flags"| vm
    vm -->|"7. bind display fields"| view

    ctrl -->|"1. pass InputData"| inPort
    inPort -->|"dispatch"| interactor
    interactor -->|"2. apply domain rules"| entity
    presenter -.->|"implements (DIP)"| outPort

    classDef klass fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef process fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    class entity,inPort,outPort,vm klass;
    class interactor,ctrl,presenter component;
    class view process;
    style entitiesRing fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style useCasesRing fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style adaptersRing fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style frameworksRing fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
```

Across the Interface Adapters ring, runtime control flows outward across the
presentation boundary while source-code imports point strictly inward via
interfaces.

- `Controller` is the first application-level point of contact after the outer
  web or UI driver, packing raw request fields into an `InputData` DTO and
  calling an inner `InputBoundary` implemented by the `Use Case Interactor`.
- After enforcing `Domain Entity` rules, the Interactor passes raw `OutputData`
  to an inner `OutputBoundary` interface implemented by an outer `Presenter`
  via DIP, reversing the compile-time dependency against the runtime call.
- `Presenter` formats raw domain types (dates, currencies, enums) into an
  immutable `ViewModel` DTO so the outer **Humble Object**, which performs
  ***zero formatting logic***, copies ready-made strings and boolean flags
  directly onto the screen.

```java
// usecase/SelectBasketOutputBoundary.java (Use Cases Ring -- Inner Port)
public interface SelectBasketOutputBoundary {
    void present(String basketName, boolean executable);        // 4 -> 5. DIP
}

// usecase/SelectBasketInteractor.java (Use Cases Ring -- inward deps only)
public class SelectBasketInteractor {
    private final SelectBasketOutputBoundary output;

    public SelectBasketInteractor(SelectBasketOutputBoundary output) {
        this.output = output;
    }

    public void execute(PositionBasket basket) {                // 1 -> 2. Entity
        output.present(basket.name(), basket.riskLimit() > 0);  // 3 -> 4. Output
    }
}

// adapter/BasketPresenter.java (Interface Adapters Ring -- implements Port)
public record BasketViewModel(String title, boolean actionEnabled) {}

public class BasketPresenter implements SelectBasketOutputBoundary {
    private BasketViewModel viewModel;

    public void present(String basketName, boolean executable) { // 5 -> 6. DTO
        this.viewModel = new BasketViewModel(basketName.toUpperCase(), executable);
    }
}
```

> [!NOTE]
> Clean Architecture's `ViewModel` is a passive formatted DTO of strings and
> flags produced by a Presenter. It is not logically equivalent to the
> stateful, observable ViewModel of WPF or Android MVVM.

### VIPER and RIBs -- Swift

Composing Clean Architecture with Passive View MVP on iOS produced **VIPER**
(**V**iew, **I**nteractor, **P**resenter, **E**ntity, **R**outing) to prevent
Apple MVC's "Massive View Controller" bottleneck, where `UIViewController`
accumulated domain logic, formatting, and navigation.

- `View` (`UIViewController` conforming to a passive protocol) is the first
  point of contact for taps, delegating every event to `Presenter`.
- `Interactor` owns one UI-independent use case and manipulates `Entity`
  objects through data stores, returning plain response structures rather than
  leaking raw `Entity` instances to `Presenter`.
- `Presenter` formats display strings without importing UIKit widgets, drives
  the passive `View` protocol, and delegates screen transitions to `Routing`
  (originally a Wireframe, now commonly called a `Router`).

```swift
// BasketContracts.swift (Passive View and Routing Protocols)
protocol BasketViewProtocol: AnyObject {
    func display(title: String)
}
protocol BasketRouterProtocol {
    func openOrderSheet(for basketId: String)
}

// BasketInteractor.swift (Use Case Holding Entities -- no UIKit import)
final class BasketInteractor {
    func loadTitle(for id: String) -> String { return "Basket " + id }
}

// BasketPresenter.swift (Coordinates Interactor, Passive View, and Router)
final class BasketPresenter {
    weak var view: BasketViewProtocol?
    private let interactor: BasketInteractor
    private let router: BasketRouterProtocol

    init(interactor: BasketInteractor, router: BasketRouterProtocol) {
        self.interactor = interactor
        self.router = router
    }

    func didTapBasket(id: String) {
        view?.display(title: interactor.loadTitle(for: id))
        router.openOrderSheet(for: id)
    }
}
```

Because VIPER anchors module hierarchies to screens, business workflows that
have no UI (such as background authentication or session orchestration) remain
awkward to model cleanly. **RIBs** (**R**outer, **I**nteractor, **B**uilder)
inverted that dependency so business-logic `Interactor` nodes drive the
application tree, humble `Router` nodes attach and detach child RIBs, `Builder`
nodes wire DI graphs, and `View` and `Presenter` become optional leaves present
only for visual nodes.

## Engineering Mechanics Comparison

The table below compares the four core presentation and state paradigms across
first user contact, reference topology, display sync mechanism, and primary
bottleneck.

| Pattern | First User Contact | Reference Topology | Sync Mechanism | Primary Bottleneck |
| --- | --- | --- | --- | --- |
| Server MVC | Controller | Controller -> Model, View | Full server HTML render | Rich client widget coupling |
| Passive MVP | View widget | View <-> Presenter -> Model | Imperative View Contract | Interface boilerplate |
| MVVM | View markup | View -> ViewModel -> Model | Declarative Binding Engine | Cascading 2-way mutations |
| Flux / Redux | Component View | View -> Store <- View | Immutable snapshot + `===` | Action and slice ceremony |

> [!NOTE]
> Architectural roles, reference boundaries, and APIs were verified on
> 2026-12-06 against official sources
> ([Martin Fowler GUI Architectures](https://martinfowler.com/eaaDev/uiArchs.html),
> [Spring Web MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html),
> [GWT MVP](https://www.gwtproject.org/articles/mvp-architecture.html),
> [WPF Data Binding](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/data/),
> [MVVM Toolkit](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/),
> [Redux Toolkit](https://redux-toolkit.js.org/introduction/getting-started),
> [Angular Components](https://angular.dev/guide/components),
> [NgRx SignalStore](https://ngrx.io/guide/signals),
> [Unity 6 UI Toolkit](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-runtime-binding.html),
> [Vaadin Flow](https://vaadin.com/docs/latest/flow/what-is-flow),
> [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html),
> [objc.io VIPER](https://www.objc.io/issues/13-architecture/viper/),
> [Uber RIBs](https://github.com/uber/RIBs)).
