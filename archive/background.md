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
(**U**nidirectional **D**ata **F**low) state management, while system-wide
architectures composed these lower-level abstractions into strict dependency
boundaries.

Each section below builds directly on the abstractions introduced earlier using
the same `PositionBasket` trading screen and includes the realistic 2026
adoption status of each pattern by domain. Plain default edges trace 1-way
unidirectional loops, while paired blue (downward) and orange (upward) edges
appear exclusively on 2-way binding paths.

## The MV* Presentation Family

Every presentation triad separates domain data, visual output, and interaction
coordination. The three MV* variants diverge on whether the Controller or the
View receives user input first, whether the Model and View stay horizontally
isolated, and whether updates travel by server HTML render, imperative
interface calls, or declarative observers.

```mermaid
flowchart TB
    subgraph mvFamily["MV* Presentation Family"]
        mvc["MVC (Core Triad)"]
        webMvc["Server Web MVC<br/>(Java Spring MVC)"]
        mvp["MVP<br/>(Passive View / Unity uGUI)"]
        presModel["Presentation Model"]
        mvvm["MVVM<br/>(WPF / .NET)"]
    end

    subgraph stateFamily["Modern State Architectures"]
        flux["Flux"]
        redux["Redux Toolkit<br/>(React)"]
        signals["Fine-Grained Signals<br/>(Angular)"]
    end

    mvc -->|"server front controller"| webMvc
    mvc -->|"view contract for testing"| mvp
    mvc -->|"UI-independent state"| presModel
    presModel -->|"declarative data binding"| mvvm
    flux -->|"single immutable store"| redux

    classDef klass fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    class mvc,webMvc,mvp,presModel,mvvm klass;
    class flux,redux,signals component;
    style mvFamily fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style stateFamily fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
```

### MVC -- Java Spring MVC (Spring Boot + Thymeleaf)

Server-side MVC splits an application horizontally into three isolated layers
coordinated by a **Front Controller**, which acts as a ***single request
router***. Every browser interaction triggers a stateless HTTP round-trip
handled first by the controller pipeline, while the Model and View remain in a
horizontal separation with zero direct references between them.

- `ControllerLayer`, which serves as the ***HTTP entry point***, receives
  every request from `Browser` and orchestrates the horizontal Model and View
  layers without letting them import each other.
  - `DispatcherServlet` intercepts incoming HTTP requests, delegates routing
    through `HandlerMapping` and `HandlerAdapter`, resolves views, and returns
    the rendered HTML response.
  - `BasketController` handles `/baskets`, loads domain data from
    `BasketService`, populates Spring's `Model` attributes, and returns the
    logical view name `"baskets"` (which `HandlerAdapter` adapts with the
    populated `Model` into a `ModelAndView`).
- `ModelLayer`, which encapsulates ***domain business state***, queries
  `PostgreSQL` and constructs domain values independently of HTML rendering.
  - `BasketService` runs business queries and translates database rows into
    domain objects.
  - `PositionBasket` holds immutable domain fields passed into Spring's `Model`
    attributes by `BasketController`.
- `ViewLayer`, which performs ***server-side HTML rendering***, formats model
  attributes into markup without referencing `BasketService` or `PostgreSQL`.
  - `ViewResolver` resolves the logical view name `"baskets"` into a concrete
    `ThymeleafView` instance returned to `DispatcherServlet`.
  - `ThymeleafView` evaluates `baskets.html` through `SpringTemplateEngine`
    when `DispatcherServlet` invokes `View.render(model)` and writes the HTML
    body to the HTTP response.

In the diagram below, `ModelLayer` and `ViewLayer` sit side by side above
`ControllerLayer`, while `PostgreSQL` and `Browser` sit below as external I/O
boundaries. The plain `1-12` loop traces one complete request-response cycle
entering at `DispatcherServlet`, querying `ModelLayer`, resolving and rendering
`ViewLayer`, and returning full HTML to `Browser`.

```mermaid
flowchart TB
    subgraph springApp["spring-mvc-app"]
        subgraph mvBand[" "]
            subgraph viewLayer["ViewLayer"]
                viewRes[ViewResolver]
                tpl["ThymeleafView (baskets.html)"]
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
    svc -->|"6. build domain list"| model
    model -->|"7. return baskets"| ctrl
    ctrl -->|"8. return view name + Model"| dispatcher
    viewRes -->|"10. select ThymeleafView"| tpl
    tpl -->|"11. render HTML response"| dispatcher
    dispatcher -->|"12. HTTP 200 full HTML"| browser

    db -->|"5. return rows"| svc
    ctrl -->|"3. load baskets"| svc
    dispatcher -->|"2. route to handler"| ctrl
    dispatcher -->|"9. resolve View"| viewRes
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

The single block below traces the `1-12` flow across `PositionBasket`,
`BasketController`, and the Spring Boot default Thymeleaf template path
(`src/main/resources/templates/baskets.html`). Because Thymeleaf's
`SpringStandardDialect` evaluates `${basket.name}` via SpEL against Java record
accessors, `baskets.html` reads model attributes without importing any service
class.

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

    @GetMapping("/baskets")                                      // 1 -> 2. route
    public String listBaskets(Model model) {
        model.addAttribute("baskets", basketService.findActive()); // 3 -> 7
        return "baskets";                                        // 8 -> 12. view
    }
}

// src/main/resources/templates/baskets.html (Spring Boot + Thymeleaf default path)
// <ul>
//   <li th:each="basket : ${baskets}" th:text="${basket.name}"></li>
// </ul>
```

Because each HTTP request produces a stateless server-rendered HTML document
with no persistent client widget graph, server-side MVC stays isolated and
testable, though every screen update pays a full-page HTTP round-trip. When
applied to rich stateful desktop or browser interfaces, native widgets hold
mutable state directly and tend to couple to both the Controller and the Model,
preventing automated unit tests from running without a live UI runtime.

> [!NOTE]
> Classic 1979 desktop Smalltalk MVC also routed input through the Controller
> first, yet allowed the View to observe the Model directly via Observer
> callbacks. In 2026, server-side MVC remains a mainstream backend choice in
> Java Spring Web MVC, ASP.NET Core MVC, Ruby on Rails, and Django (under
> **MTV**, **M**odel-**T**emplate-**V**iew, naming) for server-rendered pages
> and REST controllers, whereas stateful rich clients have moved on to
> declarative component or binding architectures.

### MVP -- Unity uGUI (C#)

MVP resolves MVC's rich-client testability bottleneck by shifting the first
point of contact from the Controller to the **View** while severing all links
between View and Model. Mainstream greenfield web and mobile projects no longer
adopt MVP because declarative rendering and reactive binding engines eliminated
imperative widget commands. MVP remains practically valid today in imperative
runtimes without built-in data binding, most notably **Unity uGUI** for games
that require keyframed Animation Clips and Timeline, in-scene Canvas authoring,
Inspector-serialized `UnityEvent` callbacks, or direct `MonoBehaviour`
references.

- `ViewLayer`, which acts as the ***first contact shell*** inside Unity's
  Canvas runtime, owns concrete widgets and exposes a plain C# interface so
  presentation logic never imports `UnityEngine`.
  - `IBasketView` (the **View Contract**, which defines a ***plain interface
    boundary***) declares C# events (`HedgeRequested`) for user clicks and
    imperative display methods (`ShowSelected`) with zero Unity dependencies.
  - `BasketView` (`MonoBehaviour` implementing `IBasketView`) attaches and
    detaches a named `Button.onClick` callback symmetrically in `OnEnable` and
    `OnDisable` (avoiding anonymous-lambda listener leaks), checks `!= null`
    explicitly against Unity's fake-null destroyed objects, and writes display
    text to `TMP_Text`.
- `PresenterLayer`, which serves as an ***imperative UI mediator***, executes
  in a pure C# assembly so NUnit EditMode tests run headlessly without
  instantiating a Scene, Canvas, or `GameObject`.
  - `BasketPresenter` implements `IDisposable`, subscribes to `IBasketView` and
    `BasketModel`, triggers model updates on user intent, pushes formatted text
    back to `IBasketView`, and unsubscribes all listeners in `Dispose()` so
    long-lived models never retain destroyed views.
- `ModelLayer`, which manages ***domain trading state***, holds state and fires
  push events only on frames where values actually change (zero per-frame
  polling inside the game loop).
  - `BasketModel` stores `SelectedBasket`, guards against redundant same-value
    writes, and raises `SelectedChanged` without referencing any UI type.

Three dependency rules keep Passive View unit-testable inside a game engine.

- `BasketView` raises raw user events through `IBasketView` and holds zero
  references to `BasketModel`.
- `BasketPresenter` depends exclusively on `IBasketView` and `BasketModel`,
  enabling an in-memory test double to verify formatting and transitions inside
  headless EditMode tests.
- Every visual update is *required* to cross an explicit method on
  `IBasketView`, and the composition root (or `BasketView.OnDestroy`) must
  invoke `presenter.Dispose()` when tearing down the screen.

In the diagram below, the plain `1-7` loop enters at `BasketView`, raises
`HedgeRequested` upward to `BasketPresenter`, updates `BasketModel`, and pushes
formatted display text downward through `IBasketView` to `TMP_Text` strictly on
state-change frames.

```mermaid
flowchart TB
    subgraph unityApp["unity-mvp-app"]
        subgraph modelLayer["ModelLayer"]
            model[BasketModel]
        end

        subgraph presenterLayer["PresenterLayer"]
            presenter[BasketPresenter]
        end

        subgraph viewLayer["ViewLayer"]
            contract["<<interface>><br/>IBasketView"]
            viewImpl["BasketView (uGUI)"]
        end
    end

    user([User])

    model -->|"4. SelectedChanged event"| presenter
    presenter -->|"5. ShowSelected(title)"| contract
    contract -.->|"6. update TMP_Text"| viewImpl
    viewImpl -.->|"7. render Canvas"| user

    user -->|"1. click Button"| viewImpl
    viewImpl -->|"2. HedgeRequested event"| presenter
    presenter -->|"3. Select('HEDGE')"| model

    classDef process   fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef klass     fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    class user process;
    class presenter,model component;
    class contract,viewImpl klass;
    style unityApp fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style modelLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style presenterLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style viewLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
```

The single block below separates pure C# domain and presentation types
(`BasketModel`, `IBasketView`, `BasketPresenter`) from the Unity uGUI
`BasketView` adapter, matching steps `1-7` in the diagram. Named
`HandleHedgeClicked` listener wiring in `OnEnable` and `OnDisable` prevents
duplicate callbacks across disable/enable cycles, while `BasketPresenter`
formats `"Active " + name` without importing `UnityEngine`.

```csharp
// Domain/BasketModel.cs (ModelLayer -- pure C# state + push event)
using System;

public sealed class BasketModel
{
    public string SelectedBasket { get; private set; } = "CORE";
    public event Action<string> SelectedChanged;

    public void Select(string name)
    {
        if (string.IsNullOrEmpty(name) || SelectedBasket == name) return;
        SelectedBasket = name;
        SelectedChanged?.Invoke(SelectedBasket);                // 4. push event
    }
}

// Presentation/IBasketView.cs (ViewLayer -- pure C# Passive View Contract)
public interface IBasketView
{
    event Action HedgeRequested;                                // 2. user intent
    void ShowSelected(string title);                            // 5. display cmd
}

// Presentation/BasketPresenter.cs (PresenterLayer -- headless testable, no Unity)
public sealed class BasketPresenter : IDisposable
{
    private readonly IBasketView _view;
    private readonly BasketModel _model;

    public BasketPresenter(IBasketView view, BasketModel model)
    {
        _view = view;
        _model = model;
        _view.HedgeRequested += HandleHedgeRequested;
        _model.SelectedChanged += HandleSelectedChanged;
        _view.ShowSelected("Active " + _model.SelectedBasket);
    }

    private void HandleHedgeRequested() => _model.Select("HEDGE"); // 3. update
    private void HandleSelectedChanged(string name) =>
        _view.ShowSelected("Active " + name);                      // 5. command

    public void Dispose()
    {
        _view.HedgeRequested -= HandleHedgeRequested;
        _model.SelectedChanged -= HandleSelectedChanged;
    }
}

// Views/BasketView.cs (ViewLayer -- uGUI MonoBehaviour, first contact for User)
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public sealed class BasketView : MonoBehaviour, IBasketView
{
    [SerializeField] private Button _hedgeButton;
    [SerializeField] private TMP_Text _label;

    public event Action HedgeRequested;

    private void OnEnable()
    {
        if (_hedgeButton != null)
            _hedgeButton.onClick.AddListener(HandleHedgeClicked);
    }

    private void OnDisable()
    {
        if (_hedgeButton != null)
            _hedgeButton.onClick.RemoveListener(HandleHedgeClicked);
    }

    private void HandleHedgeClicked() => HedgeRequested?.Invoke(); // 1 -> 2

    public void ShowSelected(string title)                         // 6 -> 7
    {
        if (_label != null) _label.SetText(title);
    }
}
```

Passive View keeps Presenter logic completely testable without UI widgets or a
live game loop, yet its imperative command style introduces linear boilerplate.
Every loading spinner, validation flag, or disabled button demands another
interface method on `IBasketView` and explicit imperative calls inside
`BasketPresenter`, while 1-to-1 View-Presenter coupling limits reusing one
Presenter across multiple views.

> [!NOTE]
> In 2026, standalone MVP is retired for greenfield mainstream web and mobile
> applications (older MVP frameworks such as Google Web Toolkit and Android MVP
> survive strictly in legacy maintenance). MVP stays practically active in
> imperative UI runtimes lacking native data binding, including Unity uGUI (for
> Animation Clips, Timeline, in-scene authoring, and `MonoBehaviour` workflows)
> and legacy WinForms or industrial tools. Martin Fowler split MVP into Passive
> View (shown above) and Supervising Controller, and keeping `BasketPresenter`
> in plain C# rather than inheriting `MonoBehaviour` (as in Unity's simpler
> demo pattern) enables headless EditMode unit testing.

### MVVM -- WPF (.NET)

MVVM eliminates MVP's manual View Contract boilerplate by introducing a
framework data binding engine, which supplies ***system-level observer sync***.
Formalized by **WPF** (**W**indows **P**resentation **F**oundation) over
**XAML** (**E**xtensible **A**pplication **M**arkup **L**anguage), MVVM keeps
the View as the first point of contact while making compile-time dependencies
strictly one-way (`View -> ViewModel -> Model`).

- `ViewLayer`, which provides ***declarative markup controls*** bound against
  an inherited `DataContext`, receives user clicks and keystrokes first without
  holding domain logic.
  - `TextBlock` uses `OneWay` binding to display read-only values whenever the
    ViewModel notifies the binding subsystem.
  - `TextBox` uses `TwoWay` binding for editable text, specifying
    `UpdateSourceTrigger=PropertyChanged` when live typing sync is needed
    because WPF `TextBox.Text` defaults to `LostFocus`.
  - `Button` binds to an `ICommand` property (`SelectBasketCommand`) with
    `CommandParameter="HEDGE"` instead of wiring imperative click handlers.
- The WPF data binding engine (backed by `System.Windows.Data.Binding` and
  `BindingExpression`), which performs ***automatic observer synchronization***,
  listens to `INotifyPropertyChanged` events and updates bound controls without
  custom glue code.
- `ViewModelLayer`, which holds ***observable presentation state***, exposes
  bindable properties and commands while holding zero references to any View or
  View interface.
  - `BasketViewModel` extends `ObservableObject` as a `partial` class (required
    by `CommunityToolkit.Mvvm` source generators), generates `SelectedBasket`
    and `SelectBasketCommand`, and delegates writes to `BasketRepo`.
- `ModelLayer`, which owns ***domain persistence***, stores basket selections
  independently of presentation bindings.
  - `BasketRepo` saves selection changes and supplies domain state to
    `BasketViewModel`.

In the diagram below, the plain `1-7` loop traces `Button` invoking
`SelectBasketCommand`, saving through `BasketRepo`, raising `PropertyChanged`,
and syncing `TextBlock` via `OneWay` binding. Paired blue (`1-2` down) and
orange (`3-5` up) edges highlight the opt-in `TwoWay` path on `TextBox` with
live `UpdateSourceTrigger=PropertyChanged`.

```mermaid
flowchart TB
    subgraph wpfApp["wpf-mvvm-app"]
        subgraph modelLayer["ModelLayer"]
            repo[BasketRepo]
        end

        subgraph vmLayer["ViewModelLayer"]
            vm[BasketViewModel]
        end

        subgraph bindingLayer["WPF Data Binding Engine"]
            engine([Binding / BindingExpression])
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
    vm -->|"3. SaveSelection()"| repo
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

The single block below connects `BasketViewModel` (using
`CommunityToolkit.Mvvm` source generators) with `BasketView.xaml` (assuming the
parent window assigns `DataContext` to `BasketViewModel`). Assigning the
generated `SelectedBasket` property raises `PropertyChanged` (direct edits to
`_selectedBasket` bypass notifications), while `UpdateSourceTrigger` keeps
`TextBox` synchronized on every keystroke.

```csharp
// ViewModels/BasketViewModel.cs (ViewModelLayer -- zero View reference)
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;

public partial class BasketViewModel : ObservableObject
{
    private readonly BasketRepo _repo;

    [ObservableProperty]
    private string _selectedBasket = "CORE";

    public BasketViewModel(BasketRepo repo) => _repo = repo;

    [RelayCommand]
    private void SelectBasket(string name)                      // 2. ICommand target
    {
        _repo.SaveSelection(name);                              // 3 -> 4. Model sync
        SelectedBasket = name;                                  // 5. PropertyChanged
    }
}

// Views/BasketView.xaml (ViewLayer -- DataContext bound to BasketViewModel)
// <StackPanel>
//   <!-- Plain 6 -> 7: OneWay display -->
//   <TextBlock Text="{Binding SelectedBasket, Mode=OneWay}" />
//   <!-- Blue 1-2 down, Orange 3-5 up: live TwoWay editable input -->
//   <TextBox Text="{Binding SelectedBasket, Mode=TwoWay,
//                   UpdateSourceTrigger=PropertyChanged}" />
//   <!-- Plain 1 -> 2: ICommand event -->
//   <Button Content="Pick Hedge"
//           Command="{Binding SelectBasketCommand}"
//           CommandParameter="HEDGE" />
// </StackPanel>
```

Because `BasketViewModel` holds no View reference, manual View contracts and
1-to-1 View coupling disappear, allowing one ViewModel to back multiple Views.
When large screens attach unconstrained `TwoWay` bindings across shared mutable
ViewModels, however, edits in one control can mutate state that cascades into
other bound controls, creating re-entrant update loops whose mutation owner is
hard to trace.

> [!NOTE]
> MVVM specialized Martin Fowler's Presentation Model (from VisualWorks
> Smalltalk's Application Model) rather than descending directly from MVP, and
> `CommunityToolkit.Mvvm` is Microsoft's active successor to the archived MVVM
> Light Toolkit. In 2026, **WPF** remains actively maintained on `.NET 10` LTS
> and `.NET 11` for Windows-only enterprise desktop software (while WinUI 3
> targets Windows-11 Store apps and Avalonia UI or .NET MAUI target
> cross-platform .NET). Other stacks are also capable of observable-binding
> MVVM with structural variations. **JavaFX** (`OpenJFX 25` LTS through `27`)
> shares WPF's observable property core (`javafx.base` `Property<T>` with
> `bind` and `bindBidirectional`), yet **FXML** lacks declarative two-way
> markup binding (`#{...}` throws `UnsupportedOperationException`), inherited
> `DataContext`, and `ICommand`, so JavaFX MVVM treats `.fxml` plus
> `fx:controller` as a thin code-behind View wired via
> `FXMLLoader.setControllerFactory` and no-arg `@FXML private void initialize()`
> (retaining fluent intermediates because JavaFX bindings use weak listeners).
> **Unity 6.3 through 6.5 UI Toolkit** also supports bounded runtime MVVM
> (`VisualElement.dataSource`, `[CreateProperty]` on concrete classes, and
> default `TwoWay` bindings) for World Space 3D, VR, URP UI Shader Graph, and
> multi-resolution HUDs, stopping default per-frame polling via opt-in
> `INotifyBindablePropertyChanged` and `IDataSourceViewHashProvider`. Android
> Jetpack `ViewModel` and Vue also implement MVVM-style presentation models.

## Component UI and Reactive State Management

Once modern frontend frameworks decomposed screens into nested UI trees instead
of monolithic templates, UI layout composition separated cleanly from state
propagation. The three pure patterns below address screen hierarchy,
centralized unidirectional snapshots, and fine-grained reactive dependency
graphs one abstraction at a time.

### Component-Based Architecture (CBA) -- React (TypeScript)

CBA replaces horizontal screen layers with vertical **Components**, which form
***isolated UI blocks*** encapsulating markup, styles, and local state inside a
nested tree. Popularized by **React**, declarative rendering models each UI
subtree as a pure function of its inputs and state (`UI = f(state)`), so state
updates reconcile the rendered tree automatically without imperative widget
commands.

- **Component Tree**, which organizes a screen into ***nested visual blocks***,
  preserves local ownership across reusable UI units without direct sibling
  references.
  - **Branch Components** (`BasketList` inside `MainPane` and `HeaderBadge`
    inside `TopBar`) accept read-only props downward from a parent and invoke
    callback props upward on user interaction.
  - **Declarative Renderer** re-evaluates affected component functions when
    state updates and reconciles DOM changes automatically.
- **Prop Drilling Bottleneck**, which forces ***intermediate parameter
  forwarding*** across unrelated ancestors whenever distant sibling branches
  must share state such as `selectedId`.
  - **Lifting State Up** moves `selectedId` into a lowest common ancestor
    (`TradePage`) so both `BasketList` and `HeaderBadge` stay synchronized.
  - **Relay Coupling** forces intermediate wrappers (`MainPane` and `TopBar`)
    to accept and forward `selectedId` or `onSelect` props they never consume,
    so changing the state shape forces edits across every container along the
    path.

The single block below demonstrates CBA and prop drilling in React TypeScript.
Clicking the button inside `BasketList` invokes `onSelect` upward through
`MainPane` into `TradePage`, which updates `selectedId` and passes the new
value back down through `TopBar` into `HeaderBadge`.

```tsx
// src/ui/TradePage.tsx (Pure CBA -- Lifting State Up + Prop Drilling)
import { useState } from 'react';

function BasketList({ onSelect }: { onSelect: (id: string) => void }) {
  return (
    <button type="button" onClick={() => onSelect('HEDGE')}>
      Select Hedge
    </button>
  );
}

function MainPane({ onSelect }: { onSelect: (id: string) => void }) {
  return <BasketList onSelect={onSelect} />;            // relay only
}

function HeaderBadge({ selectedId }: { selectedId: string }) {
  return <span>Active {selectedId}</span>;
}

function TopBar({ selectedId }: { selectedId: string }) {
  return <HeaderBadge selectedId={selectedId} />;       // relay only
}

export function TradePage() {
  const [selectedId, setSelectedId] = useState('CORE'); // lifted state
  return (
    <section>
      <TopBar selectedId={selectedId} />
      <MainPane onSelect={setSelectedId} />
    </section>
  );
}
```

Component isolation excels at local UI reuse, yet deep multi-pane screens turn
prop drilling into fragile boilerplate whenever shared trading state crosses
unrelated branches.

> [!NOTE]
> Before adopting an external state store, React mitigates shallow prop chains
> through component composition (`children`) and deeper shared trees through
> Context. Other major frameworks also implement CBA as their core UI
> foundation, including **Angular** (standalone components with `input()` and
> `output()`), **Vue** (Single-File Components), **Jetpack Compose**
> (composables paired with Android `ViewModel` and `StateFlow`), and
> **SwiftUI** (`@Observable` models).

### Unidirectional Data Flow (Flux and Redux) -- Redux Toolkit (React)

Flux and Redux resolve both cascading two-way mutations and prop drilling by
extracting shared client state into a centralized **Store**, which manages
***immutable state snapshots*** updated strictly along a one-way cycle. The
rendered component remains the first point of contact for user clicks, yet no
component mutates shared state directly or references sibling branches.

- `StoreLayer`, which owns ***centralized immutable state***, coordinates every
  state transition and subscriber notification outside the component tree.
  - `Store` accepts dispatched **Actions**, which describe ***user intent
    events*** (`{ type: 'basket/selectBasket', payload: 'HEDGE' }`), runs the
    reducer with `(prevState, action)`, saves the next snapshot, and notifies
    subscribed components.
  - `Pure Reducer` computes ***immutable state transitions*** synchronously
    from `(prevState, action)` without side effects, using Immer structural
    sharing inside **RTK** (**R**edux **T**ool**k**it) `createSlice`.
  - `Immutable State` stores the current read-only snapshot queried by
    subscribers after each dispatch.
- `ComponentTree`, which renders ***isolated UI views***, keeps sibling
  branches decoupled by interacting exclusively with `StoreLayer`.
  - `BasketList.tsx` acts as the first point of contact for user clicks,
    dispatching `selectBasket('HEDGE')` through a pre-typed `useAppDispatch`
    hook.
  - `HeaderBadge.tsx` reads state through a **Selector** passed to
    `useAppSelector` (optionally memoized with `createSelector` for derived
    objects or expensive computations), which compares previous and next
    returned values using strict equality (`===`) and re-renders only when the
    selected value changes.

In the diagram below, the plain `1-7` one-way loop enters at `BasketList.tsx`,
dispatches `selectBasket('HEDGE')` to `Store`, executes `Pure Reducer` to
produce a new `Immutable State` snapshot, and notifies `HeaderBadge.tsx` via
`useSelector` without any sibling reference.

```mermaid
flowchart TB
    subgraph reduxApp["react-redux-app"]
        subgraph storeLayer["StoreLayer"]
            reducer[Pure Reducer]
            state[(Immutable State)]
            store[Store]
        end

        subgraph compTree["ComponentTree"]
            listComp[BasketList.tsx]
            badgeComp[HeaderBadge.tsx]
        end
    end

    user([User])

    reducer -->|"4. return new state"| state
    state -.->|"5. save snapshot"| store
    store -.->|"6. notify useSelector (===)"| badgeComp
    badgeComp -.->|"7. render UI"| user

    user -->|"1. click Select Hedge"| listComp
    listComp -->|"2. dispatch(selectBasket('HEDGE'))"| store
    store -->|"3. reducer(prevState, action)"| reducer

    classDef process   fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef klass     fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef database  fill:#FAF5FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    class user process;
    class store,reducer component;
    class listComp,badgeComp klass;
    class state database;
    style reduxApp fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style storeLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style compTree fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
```

The single block below implements the `1-7` Redux Toolkit cycle using pre-typed
`useAppDispatch` and `useAppSelector` hooks across `basketSlice.ts`,
`store.ts`, `BasketList.tsx`, and `HeaderBadge.tsx`. Because `HeaderBadge`
selects `s.basket.selectedId` directly, incrementing `count` without changing
`selectedId` yields an identical string reference (`===`) and skips
re-rendering `HeaderBadge`.

```tsx
// src/store/basketSlice.ts (StoreLayer -- Pure Reducer + Immutable State)
import { createSlice, type PayloadAction } from '@reduxjs/toolkit';

const basketSlice = createSlice({
  name: 'basket',
  initialState: { selectedId: 'CORE', count: 1 },
  reducers: {
    selectBasket(state, action: PayloadAction<string>) { // 3 -> 4. new state
      state.selectedId = action.payload;
      state.count += 1;
    },
  },
});
export const { selectBasket } = basketSlice.actions;
export default basketSlice.reducer;

// src/store/store.ts (StoreLayer -- Store + Pre-Typed React-Redux Hooks)
import { configureStore } from '@reduxjs/toolkit';
import { useDispatch, useSelector } from 'react-redux';
import basketReducer from './basketSlice';

export const store = configureStore({ reducer: { basket: basketReducer } });
export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppSelector = useSelector.withTypes<RootState>();

// src/ui/BasketList.tsx (ComponentTree -- first contact, dispatches Action)
import { selectBasket } from '../store/basketSlice';
import { useAppDispatch } from '../store/store';

export function BasketList() {
  const dispatch = useAppDispatch();
  return (
    <button
      type="button"
      onClick={() => dispatch(selectBasket('HEDGE'))} // 1 -> 2. dispatch Action
    >
      Select Hedge
    </button>
  );
}

// src/ui/HeaderBadge.tsx (ComponentTree -- subscribes via strict equality)
import { useAppSelector } from '../store/store';

export function HeaderBadge() {
  const selected = useAppSelector((s) => s.basket.selectedId); // 6. === check
  return <span>Active {selected}</span>;                       // 7. render UI
}
```

Routing every mutation through explicit actions, slices, and pure reducers
makes state transitions deterministic and replayable at the expense of notable
ceremony and coarse selector re-evaluation on every dispatch.

> [!NOTE]
> Facebook's archived Flux architecture coordinated multiple mutable stores
> through a singleton `Dispatcher`, whereas Redux combined Flux with The Elm
> Architecture into one immutable store (and Cycle.js pioneered **MVI**,
> **M**odel-**V**iew-**I**ntent, via reactive streams). **Angular** is also
> capable of this exact Redux pattern through **`@ngrx/store`** (`createAction`,
> `createFeature`, `createReducer`, and `store.selectSignal`) paired with
> `@ngrx/effects`. In 2026 greenfield practice, classic Redux Toolkit and
> `@ngrx/store` are reserved for large enterprise apps requiring strict **CQRS**
> (**C**ommand **Q**uery **R**esponsibility **S**egregation), global action
> audit trails, or Redux DevTools time-travel, while server cache moves to
> TanStack Query or RTK Query, lightweight **Zustand** leads greenfield React
> client UI state, and **Pinia** serves as the official Vue 3 store superseding
> deprecated Vuex.

### Fine-Grained Signal Reactivity -- Angular Signals (TypeScript)

Fine-grained signal reactivity resolves both prop drilling and Redux action or
reducer ceremony by replacing coarse store snapshots and subtree diffing with a
**Signal Graph**, which forms a ***pull-based dependency network***. Each
reactive node tracks exactly which derived computations and UI views read it,
updating only subscribed consumers on state writes.

- `SignalGraph`, which tracks ***fine-grained reactive nodes*** shared across
  unrelated branches via **DI** (**D**ependency **I**njection), eliminates both
  intermediate prop relays and global action boilerplate.
  - `WritableSignal` (`signal()`) holds mutable state privately behind a
    read-only projection (`asReadonly()`) so only explicit state methods can
    write to it.
  - `ComputedSignal` (`computed()`) is lazily evaluated and memoized,
    automatically tracking every signal read during execution. When an upstream
    signal changes, dependents are marked stale without eager cascading work
    and recompute only when pulled by an active consumer.
- `ComponentTree`, which binds ***targeted reactive views***, stays decoupled
  across siblings without virtual DOM tree diffing.
  - `BasketList` acts as the first point of contact for user clicks, calling
    `state.select('HEDGE')` on the injected `BasketState` service.
  - `HeaderBadge` reads `state.badgeLabel()` directly inside its template,
    subscribing that view to the signal graph so zoneless (default in Angular
    v21+) and `OnPush` (default in Angular v22+) execution refreshes only
    `HeaderBadge` when `Object.is` detects a new value.

In the diagram below, the plain `1-6` one-way flow enters at `BasketList`,
updates `selectedId` inside `BasketState`, marks `badgeLabel` stale lazily, and
refreshes `HeaderBadge` directly on read without walking unrelated subtrees.

```mermaid
flowchart TB
    subgraph ngSignalsApp["angular-signals-app"]
        subgraph signalGraph["SignalGraph (DI)"]
            svc[BasketState]
            sig["selectedId (signal)"]
            comp["badgeLabel (computed)"]
        end

        subgraph compTree["ComponentTree"]
            listComp[BasketList]
            badgeComp[HeaderBadge]
        end
    end

    user([User])

    svc -->|"3. set('HEDGE')"| sig
    sig -.->|"4. mark stale (lazy)"| comp
    comp -.->|"5. pull on read (Object.is)"| badgeComp
    badgeComp -.->|"6. render UI"| user

    user -->|"1. click Select Hedge"| listComp
    listComp -->|"2. state.select('HEDGE')"| svc

    classDef process   fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef klass     fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    class user process;
    class svc component;
    class sig,comp,listComp,badgeComp klass;
    style ngSignalsApp fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style signalGraph fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style compTree fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
```

The single block below implements the `1-6` signal graph across `BasketState`,
`BasketList`, and `HeaderBadge` using `@Injectable({ providedIn: 'root' })`
(compatible across Angular v19 through v22, with `@Service()` available as a
v22 shorthand). Keeping `selectedState` private with `.asReadonly()` preserves
unidirectional write control without actions or reducers.

```ts
// src/app/trade/basket-state.service.ts (SignalGraph -- DI Signal Service)
import { Injectable, computed, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class BasketState {
  private readonly selectedState = signal('CORE');
  readonly selectedId = this.selectedState.asReadonly();
  readonly badgeLabel = computed(() => `Active ${this.selectedId()}`); // 4. lazy

  select(id: string): void {
    this.selectedState.set(id);                                        // 3. write
  }
}

// src/app/trade/basket-list.ts (ComponentTree -- first contact)
import { Component, inject } from '@angular/core';

@Component({
  selector: 'app-basket-list',
  template: `
    <button type="button" (click)="state.select('HEDGE')">Select Hedge</button>
  `,
})
export class BasketList {
  protected readonly state = inject(BasketState);                      // 1 -> 2
}

// src/app/trade/header-badge.ts (ComponentTree -- fine-grained consumer)
@Component({
  selector: 'app-header-badge',
  template: `<span>{{ state.badgeLabel() }}</span>`,                   // 5 -> 6
})
export class HeaderBadge {
  protected readonly state = inject(BasketState);
}
```

Fine-grained signal graphs eliminate action boilerplate and tree-wide diffing,
yet direct method calls across many services omit a centralized action log, so
auditing complex cross-feature workflows can become harder than in Redux.

> [!NOTE]
> **SolidJS** pioneered compile-time fine-grained signals with zero virtual DOM
> and single-run component setup functions. **Vue** (`ref` and `computed`),
> **Svelte** (`$state` and `$derived`), **Preact Signals**, and Angular's
> **`@ngrx/signals` `SignalStore`** (adding immutable `patchState` structure
> and an optional `@ngrx/signals/events` plugin) implement the same reactive
> signal-graph paradigm, which serves as the primary 2026 greenfield baseline
> for modern web reactivity.

## Application-Wide System Architectures

At the highest abstraction level, system-wide architectures govern compile-time
dependencies across business policies, use cases, navigation, and delivery
mechanisms. They compose earlier abstractions such as **DIP** (**D**ependency
**I**nversion **P**rinciple), Passive View Presenters, **DTO** (**D**ata
**T**ransfer **O**bject) boundaries, and DI containers inside strict modular
rings.

### Clean Architecture -- Java

Clean Architecture isolates domain policies across four concentric rings
governed by the **Dependency Rule**, which mandates ***strictly inward
dependencies***. Inner business code never imports outer UI frameworks,
databases, or web servers, allowing any delivery mechanism to change
independently of core policy.

- `Entities Ring`, which holds ***enterprise business rules*** independent of
  any delivery mechanism or application workflow.
  - `Domain Entity` (`PositionBasket`) encapsulates core trading attributes and
    domain invariants such as `isExecutable()`.
- `Use Cases Ring`, which orchestrates ***application-specific workflows***
  using inward references and boundary interfaces only.
  - `InputBoundary` declares the inward entry port accepting a plain
    `InputData` DTO rather than HTTP payloads or Entities.
  - `Use Case Interactor` implements `InputBoundary`, retrieves `PositionBasket`
    through an inner gateway interface, enforces business rules, and passes a
    plain `OutputData` DTO to `OutputBoundary`.
  - `OutputBoundary` declares an inner output port implemented by an outer
    `Presenter` via DIP, reversing the compile-time dependency against the
    runtime call.
- `Interface Adapters Ring`, which handles ***boundary format translation***
  between use cases and outer delivery drivers.
  - `Controller` acts as the first application-level point of contact after the
    outer web or UI driver, packing raw request fields into `InputData` and
    calling `InputBoundary`.
  - `Presenter` implements `OutputBoundary` and converts raw `OutputData`
    values (dates, currencies, enums) into an immutable `ViewModel` DTO of
    ready-to-render strings and flags.
  - `ViewModel (Formatted DTO)` carries formatted presentation values with zero
    observable binding code and zero references to outer UI drivers.
- `Frameworks and Drivers Ring`, which hosts ***outer delivery drivers***
  (UI frameworks, web servers, and databases) outside the application core.
  - `Humble View` applies the **Humble Object** pattern, which performs
    ***zero formatting logic***, reading ready-made strings and boolean flags
    from `ViewModel` so complex presentation formatting stays unit-testable in
    `Presenter`.

In the diagram below, solid arrows (`-->`) trace runtime control and data flow
across steps `1-7`, while dashed arrows (`-.->`) trace compile-time
dependencies (`implements` and `reads`) pointing strictly inward across every
ring boundary.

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
    outPort -->|"5. invoke via DIP"| presenter
    presenter -->|"6. build formatted DTO"| vm
    vm -->|"7. display data"| view

    ctrl -->|"1. pass InputData"| inPort
    inPort -->|"dispatch"| interactor
    interactor -->|"2. apply domain rules"| entity
    interactor -.->|"implements"| inPort
    presenter -.->|"implements (DIP)"| outPort
    view -.->|"reads (inward dep)"| vm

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

The single block below enforces strict inward boundaries across the Entities,
Use Cases, and Interface Adapters rings, matching steps `1-6` in the diagram.
No `PositionBasket` Entity crosses the boundary, because
`SelectBasketInteractor` implements `SelectBasketInputBoundary`, loads the
Entity via `BasketGateway`, and hands a plain `SelectBasketOutputData` DTO
across `SelectBasketOutputBoundary` to `BasketPresenter`.

```java
// domain/PositionBasket.java (Entities Ring)
public record PositionBasket(String id, String name, double riskLimit) {
    public boolean isExecutable() { return riskLimit > 0; }
}

// usecase/SelectBasketInputData.java (Use Cases Ring -- Input DTO)
public record SelectBasketInputData(String basketId) {}

// usecase/SelectBasketInputBoundary.java (Use Cases Ring -- Input Port)
public interface SelectBasketInputBoundary {
    void execute(SelectBasketInputData input);                  // 1. inward call
}

// usecase/SelectBasketOutputData.java (Use Cases Ring -- Output DTO)
public record SelectBasketOutputData(String basketName, boolean executable) {}

// usecase/SelectBasketOutputBoundary.java (Use Cases Ring -- DIP Output Port)
public interface SelectBasketOutputBoundary {
    void present(SelectBasketOutputData output);                // 4 -> 5. DIP
}

// usecase/BasketGateway.java (Use Cases Ring -- Inner Data Port)
public interface BasketGateway {
    PositionBasket findById(String id);
}

// usecase/SelectBasketInteractor.java (Use Cases Ring -- inward deps only)
public class SelectBasketInteractor implements SelectBasketInputBoundary {
    private final BasketGateway gateway;
    private final SelectBasketOutputBoundary output;

    public SelectBasketInteractor(
            BasketGateway gateway, SelectBasketOutputBoundary output) {
        this.gateway = gateway;
        this.output = output;
    }

    @Override
    public void execute(SelectBasketInputData input) {          // 1 -> 2. Entity
        PositionBasket basket = gateway.findById(input.basketId());
        output.present(new SelectBasketOutputData(              // 3 -> 4. DTO
                basket.name(), basket.isExecutable()));
    }
}

// adapter/BasketViewModel.java (Interface Adapters Ring -- Passive DTO)
public record BasketViewModel(String title, boolean actionEnabled) {}

// adapter/BasketPresenter.java (Interface Adapters Ring -- implements Port)
public class BasketPresenter implements SelectBasketOutputBoundary {
    private BasketViewModel viewModel;

    @Override
    public void present(SelectBasketOutputData output) {        // 5 -> 6. format
        this.viewModel = new BasketViewModel(
                output.basketName().toUpperCase(), output.executable());
    }

    public BasketViewModel viewModel() { return viewModel; }
}
```

> [!NOTE]
> Clean Architecture's `ViewModel` is a passive formatted DTO of strings and
> flags produced by a Presenter, not logically equivalent to the stateful,
> observable ViewModel of WPF or JavaFX MVVM. Robert C. Martin's 2012 blog
> places abstract MVC Views inside Interface Adapters, whereas *Clean
> Architecture* (2017, Chapters 22-23) separates concrete UI rendering into an
> outer Humble Object at the Frameworks and Drivers boundary. In 2026
> enterprise backends across Java (Spring Boot modular monoliths), C# (.NET),
> Go, and TypeScript, pragmatic Clean and Hexagonal (Ports and Adapters)
> architectures remain widely adopted wherever domain rules require isolation
> from web and persistence frameworks, while teams avoid mandatory multi-layer
> DTO conversion on simple CRUD endpoints.

## Engineering Mechanics and 2026 Domain Status

The table below compares the six pure UI and state paradigms across first user
contact, reference topology, display sync mechanism, and realistic 2026
greenfield adoption. Each design trades a specific bottleneck for its
guarantees, progressing from full-page HTTP round-trips (Server MVC) and
imperative interface boilerplate (Passive MVP) to cascading two-way mutations
(MVVM), prop drilling (CBA), action or reducer ceremony (Flux and Redux), and
implicit graph auditability (Signals).

| Pattern      | First Contact | Reference Topology                | Sync Mechanism        | 2026 Greenfield Status              |
| ------------ | ------------- | --------------------------------- | --------------------- | ----------------------------------- |
| Server MVC   | Controller    | Controller -> Model, View         | Server HTML render    | Active on web backends (Spring MVC) |
| Passive MVP  | View widget   | View <-> Presenter -> Model       | Imperative contract   | Imperative UIs (Unity uGUI)         |
| MVVM         | View control  | View -> ViewModel -> Model        | Declarative binding   | Desktop and Unity UI Toolkit        |
| CBA          | Component     | Parent -> Child props / callbacks | Declarative tree diff | Universal modern UI foundation      |
| Flux / Redux | Component     | ViewA -> Action -> Store <- ViewB | Immutable + `===`     | Enterprise (RTK / NgRx Store)       |
| Signals      | Component     | ViewA -> Signal Graph -> ViewB    | Lazy pull-based graph | Primary reactive web default        |

> [!NOTE]
> Architectural roles, reference boundaries, APIs, and 2026 adoption statuses
> were verified on 2026-12-06 against official sources
> ([Martin Fowler GUI Architectures](https://martinfowler.com/eaaDev/uiArchs.html),
> [Spring Web MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html),
> [Thymeleaf + Spring](https://www.thymeleaf.org/doc/tutorials/3.1/thymeleafspring.html),
> [Unity 6.5 UI Comparison](https://docs.unity3d.com/6000.5/Documentation/Manual/UI-system-compare.html),
> [Unity 6.5 UI Toolkit Binding](https://docs.unity3d.com/6000.5/Documentation/Manual/UIE-runtime-binding.html),
> [WPF Data Binding](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/data/),
> [MVVM Toolkit](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/),
> [OpenJFX FXML](https://openjfx.io/javadoc/26/javafx.fxml/javafx/fxml/doc-files/introduction_to_fxml.html),
> [OpenJFX Property](https://openjfx.io/javadoc/25/javafx.base/javafx/beans/property/Property.html),
> [React Context](https://react.dev/learn/passing-data-deeply-with-context),
> [Redux Toolkit](https://redux-toolkit.js.org/tutorials/quick-start),
> [Angular Signals](https://angular.dev/guide/signals),
> [NgRx Store](https://ngrx.io/guide/store),
> [NgRx SignalStore](https://ngrx.io/guide/signals/signal-store),
> [Zustand](https://zustand.docs.pmndrs.rs/),
> [Pinia](https://pinia.vuejs.org/introduction.html),
> [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)).
