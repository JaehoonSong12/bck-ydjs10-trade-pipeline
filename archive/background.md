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
the same `PositionBasket` trading screen. Plain default edges trace 1-way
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
> callbacks. Server-side frameworks such as Java Spring Web MVC, ASP.NET Core
> MVC, and Ruby on Rails keep Model and View strictly isolated across a single
> request-response cycle. Django applies the same server triad under **MTV**
> (**M**odel-**T**emplate-**V**iew) naming.

### MVP -- Google Web Toolkit (GWT)

MVP resolves MVC's rich-client testability bottleneck by shifting the first
point of contact from the Controller to the **View** while severing all links
between View and Model. In the **Passive View** pattern popularized by **GWT**
(**G**oogle **W**eb **T**oolkit), widgets become a thin shell behind an
interface contract so presentation logic runs inside a plain **JRE** (**J**ava
**R**untime **E**nvironment) without launching a browser.

- `ViewLayer`, which acts as the ***first contact shell*** for user clicks,
  owns concrete UI widgets and hides them behind an explicit contract so the
  Presenter never imports widget classes.
  - `BasketView` (the **View Contract**, which defines a ***plain interface
    boundary***) declares imperative display methods (`setLoading`,
    `showBaskets`) and a nested `Presenter` callback interface wired via
    `setPresenter`.
  - `BasketViewImpl` extends GWT's `Composite`, initializes its widget tree via
    `initWidget`, forwards button clicks to `presenter.onLoadClicked()`, and
    updates widgets imperatively (`spinner.setVisible`, `listBox.clear`, and
    `listBox.addItem`).
- `PresenterLayer`, which serves as an ***imperative UI mediator***, owns
  screen interaction logic and coordinates the View and Model without widget
  dependencies.
  - `BasketPresenter` implements `BasketView.Presenter`, registers itself
    through `view.setPresenter(this)`, invokes asynchronous data fetches, and
    commands `BasketView` step by step.
- `ModelLayer`, which manages ***domain data access***, supplies basket names
  independently of widget state.
  - `BasketServiceAsync` executes asynchronous GWT-RPC calls and returns
    results through `AsyncCallback<List<String>>` so the single-threaded
    browser event loop can paint the loading spinner before data arrives.

Three dependency rules keep Passive View fully unit-testable.

- `BasketViewImpl` holds a reference only to the `BasketView.Presenter`
  callback interface, never to `ModelLayer`.
- `BasketPresenter` holds references only to the `BasketView` interface and
  `BasketServiceAsync`, allowing unit tests to substitute an in-memory fake
  `BasketView` inside a plain JRE.
- Every UI state transition is *required* to pass through an explicit method on
  `BasketView`, creating a 1-to-1 imperative loop between one View and one
  Presenter.

In the diagram below, the plain `1-7` loop enters at `BasketViewImpl`,
delegates upward to `BasketPresenter` and `BasketServiceAsync`, and drives
widget updates back downward strictly through the `BasketView` interface.

```mermaid
flowchart TB
    subgraph gwtApp["gwt-mvp-app"]
        subgraph modelLayer["ModelLayer"]
            svc[BasketServiceAsync]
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

    svc -->|"4. AsyncCallback onSuccess"| presenter
    presenter -->|"5. showBaskets / setLoading"| contract
    contract -.->|"6. update widgets"| viewImpl
    viewImpl -.->|"7. render UI"| user

    user -->|"1. click Load"| viewImpl
    viewImpl -->|"2. presenter.onLoadClicked()"| presenter
    presenter -->|"3. findActiveNames(callback)"| svc

    classDef process   fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef klass     fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    class user process;
    class presenter,svc component;
    class contract,viewImpl klass;
    style gwtApp fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style modelLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style presenterLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    style viewLayer fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
```

The single block below implements GWT's Part II MVP contract across
`BasketView`, `BasketPresenter`, and `BasketViewImpl`, matching steps `1-7` in
the diagram. `BasketViewImpl` clears and repopulates `ListBox` via `clear()`
and `addItem()`, while `BasketPresenter` toggles the loading indicator across
an asynchronous `AsyncCallback`.

```java
// src/trade/BasketView.java (ViewLayer -- Passive View Contract)
public interface BasketView extends IsWidget {
    interface Presenter {
        void onLoadClicked();
    }

    void setPresenter(Presenter presenter);
    void setLoading(boolean loading);
    void showBaskets(List<String> names);
}

// src/trade/BasketPresenter.java (PresenterLayer -- imperative commands)
public class BasketPresenter implements BasketView.Presenter {
    private final BasketView view;
    private final BasketServiceAsync service;

    public BasketPresenter(BasketView view, BasketServiceAsync service) {
        this.view = view;
        this.service = service;
        this.view.setPresenter(this);
    }

    @Override
    public void onLoadClicked() {                               // 2. handle click
        view.setLoading(true);                                  // 5. command View
        service.findActiveNames(new AsyncCallback<List<String>>() { // 3. RPC
            @Override
            public void onSuccess(List<String> names) {         // 4. callback
                view.showBaskets(names);                        // 5. command View
                view.setLoading(false);
            }

            @Override
            public void onFailure(Throwable caught) {
                view.setLoading(false);
            }
        });
    }
}

// src/trade/BasketViewImpl.java (ViewLayer -- first contact for User)
public class BasketViewImpl extends Composite implements BasketView {
    private Presenter presenter;
    @UiField Button loadButton;
    @UiField Image spinner;
    @UiField ListBox listBox;

    public BasketViewImpl() {
        initWidget(uiBinder.createAndBindUi(this));             // required init
    }

    @Override
    public void setPresenter(Presenter presenter) { this.presenter = presenter; }

    @UiHandler("loadButton")
    void onLoadButtonClick(ClickEvent event) {                  // 1 -> 2. click
        if (presenter != null) { presenter.onLoadClicked(); }
    }

    @Override
    public void setLoading(boolean loading) { spinner.setVisible(loading); } // 6

    @Override
    public void showBaskets(List<String> names) {               // 6. update list
        listBox.clear();
        for (String name : names) {
            listBox.addItem(name);
        }
    }
}
```

Passive View makes Presenter logic completely testable without UI widgets, yet
its imperative command style introduces linear boilerplate. Every loading
spinner, validation flag, or disabled button demands another interface method
on `BasketView` and explicit imperative calls inside `BasketPresenter`, while
1-to-1 View-Presenter coupling limits reusing one Presenter across multiple
screens.

> [!NOTE]
> Martin Fowler divided MVP into Passive View (shown above) and Supervising
> Controller, where the View retains simple data binding while the Presenter
> handles complex interactions. GWT recommended MVP as optional best practice
> without mandating a required View base class, and GWT's earlier Part I style
> exposed widget handler interfaces (`HasClickHandlers`) so Views held no
> Presenter reference at all.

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
> it does not require two-way binding everywhere. WPF defaults most dependency
> properties to `OneWay` while editable controls such as `TextBox.Text` default
> to `TwoWay` with `UpdateSourceTrigger=LostFocus`. `CommunityToolkit.Mvvm` is
> Microsoft's active successor to the archived MVVM Light Toolkit.

## Component UI and Unidirectional State Management

Once web and mobile toolkits decomposed screens into nested UI trees instead of
monolithic templates, two orthogonal engineering problems separated clearly. UI
architecture governs how visual blocks compose into a hierarchy, whereas state
management architecture governs how shared data propagates across isolated
branches without bidirectional mutation cascades.

### Component-Based Architecture and Prop Drilling

CBA replaces horizontal screen layers with vertical **Components**, which form
***isolated UI blocks*** encapsulating markup, styles, and local state inside a
nested tree. Under declarative rendering, each UI subtree behaves as a pure
projection of its inputs and state (`UI = f(state)`), so updating state
reconciles the display automatically without manual widget commands.

- **Component Tree**, which organizes a screen into ***nested visual blocks***,
  preserves local ownership across reusable UI pieces.
  - **Branch Components** (such as `BasketList` in the main trading pane and
    `HeaderBadge` in the top navigation bar) accept inputs downward from a
    parent and emit events upward without holding direct references to sibling
    components.
  - **Declarative Renderer** diffs and updates the rendered tree automatically
    when inputs or local state change, replacing imperative Presenter commands.
- **Cross-Branch State Sharing** addresses **prop drilling**, which forces
  ***intermediate parameter forwarding*** whenever distant siblings need shared
  state such as `selectedId`.
  - **Local Mitigations** keep state close to consumers, as React mitigates
    shallow chains with component composition (`children`) and deeper shared
    trees with Context before introducing external stores.
  - **Screen-Level State Holders** remain standard across ecosystems despite
    declarative rendering, including Android `ViewModel` with `StateFlow` in
    Jetpack Compose, injectable Services with Signals in Angular, and
    `@Observable` models in SwiftUI.

Lifting `selectedId` to a root ancestor couples every intermediate container
along the tree path to props it never consumes, so changing the shape of
`selectedId` forces cascading edits across unrelated relay components.

### Flux and Redux (Unidirectional Data Flow) -- Redux Toolkit (React)

Flux and Redux resolve both cascading two-way mutations and prop drilling by
extracting shared client state into a centralized **Store**, which manages
***immutable state snapshots*** updated strictly along a one-way cycle. The
rendered Component remains the first point of contact for user clicks, yet no
component mutates shared state directly or references sibling branches.

- `StoreLayer`, which owns ***centralized immutable state***, coordinates every
  state transition and subscriber notification outside the UI tree.
  - `Store` accepts dispatched **Actions**, which describe ***user intent
    events*** (`{ type: 'basket/selectBasket', payload: 'HEDGE' }`), calls the
    reducer with the previous state and action, saves the next snapshot, and
    notifies subscribed components.
  - `Pure Reducer` computes ***immutable state transitions*** synchronously
    from `(prevState, action)` without side effects, using Immer structural
    sharing inside **RTK** (**R**edux **T**ool**k**it) `createSlice`.
  - `Immutable State` stores the current read-only snapshot inspected by
    subscribers after each dispatch.
- `ComponentTree`, which renders ***isolated UI views***, keeps sibling
  branches decoupled by communicating exclusively with `StoreLayer`.
  - `BasketList.tsx` acts as the first point of contact for clicks, dispatching
    `selectBasket('HEDGE')` through a pre-typed `useAppDispatch` hook.
  - `HeaderBadge.tsx` reads state through a **Selector** passed to
    `useAppSelector` (optionally memoized with `createSelector` for derived
    objects or expensive computations), which compares the previous and next
    selected values with strict equality (`===`) and re-renders only when the
    selected value changes rather than whenever an unrelated slice field
    updates.

In the diagram below, the plain `1-7` one-way loop enters at `BasketList.tsx`,
dispatches `selectBasket('HEDGE')` to `Store`, executes `Pure Reducer` to build
a new `Immutable State` snapshot, and notifies `HeaderBadge.tsx` through
`useSelector` without any link between sibling components.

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

The single block below implements the `1-7` Redux Toolkit flow using pre-typed
`useAppDispatch` and `useAppSelector` hooks across `basketSlice.ts`,
`store.ts`, `BasketList.tsx`, and `HeaderBadge.tsx`. Because `HeaderBadge`
selects `s.basket.selectedId` directly, incrementing `count` without changing
`selectedId` produces an identical string reference (`===`) and skips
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

Routing every mutation through explicit actions and pure reducers makes state
transitions deterministic and replayable at the expense of extra action,
dispatcher, and reducer ceremony. When an application needs shared client state
without centralized event logs, Zustand preserves lightweight immutable
action-driven updates in React, while Pinia removes Vuex's strict mutation
layer in Vue through lightweight reactive actions and direct state patching.

> [!NOTE]
> Facebook's archived Flux architecture coordinated multiple mutable stores
> through a singleton `Dispatcher`, whereas Redux combined Flux with The Elm
> Architecture into one immutable store. **MVI** (**M**odel-**V**iew-**I**ntent),
> pioneered in Cycle.js ahead of Redux, applies the same UDF cycle via reactive
> streams and remains active on Android through Mavericks, Orbit MVI, and
> native Jetpack Compose with `StateFlow`.

### Hybrid Framework Composition -- Angular with Signals and NgRx

Assuming CBA, MVVM role separation, and UDF stores as distinct abstractions
clarifies how modern frameworks combine them by scope. In Angular, the HTML
template is the first point of contact for user clicks, default bindings run
strictly one way (`[prop]` down and `(event)` up), and two-way `[()]` bindings
(`[(ngModel)]` on form controls or `model()` inputs between components) remain
explicit opt-ins.

- **Local Component Scope**, which pairs ***local component state*** with its
  template inside one visual block, keeps screen-local state self-contained
  without global store indirection.
  - **Component Class** holds local Signals and event handlers without global
    reducer boilerplate.
  - **HTML Template** projects Signal reads declaratively and delegates clicks
    upward to class methods.
- **Shared DI Scope**, which distributes ***reactive service state*** across
  sibling branches without prop drilling, relies on Angular's **DI**
  (**D**ependency **I**njection) graph.
  - **Injectable Services and Signals** expose shared reactive state and
    refresh only components whose templates read a changed signal under
    `OnPush` (the default starting in Angular v22) or zoneless change
    detection.
- **Structured Store Scope**, which adds ***immutable state contracts*** at
  enterprise scale, layers **NgRx** directly onto Angular's DI container.
  - **`SignalStore` (`@ngrx/signals`)** manages local, feature, or global
    (`{ providedIn: 'root' }`) state via immutable `patchState` updates and
    fine-grained Signals.
  - **`@ngrx/store` and `@ngrx/effects`** provide Redux-inspired actions,
    reducers, selectors, and RxJS side-effect streams for app-wide event
    pipelines.

The single block below defines a global `BasketStore` using `@ngrx/signals` and
injects it into `BasketList` via `inject()`. Clicking the button updates
`selectedId` through an immutable `patchState` call, notifying only templates
that read `store.selectedId()`.

```ts
// src/app/trade/basket.store.ts (DI SignalStore -- immutable patchState)
import { patchState, signalStore, withMethods, withState } from '@ngrx/signals';

export const BasketStore = signalStore(
  { providedIn: 'root' },
  withState({ selectedId: 'CORE' }),
  withMethods((store) => ({
    select(id: string) {
      patchState(store, { selectedId: id }); // immutable partial state update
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
> and `@ngrx/store` is inspired by Redux rather than a literal clone.

## Domain-Specific Runtime Compositions

Outside browser **SPA** (**S**ingle-**P**age **A**pplication) frameworks,
specialized runtimes adapt MVP, MVVM, component trees, and signals to enforce
real-time frame budgets or server-hosted UI execution.

### Real-Time Game UI -- Unity (C#)

Game interfaces execute inside a fixed millisecond frame loop shared with
physics and rendering, where uncontrolled per-frame binding checks can trigger
garbage-collection pressure and frame-rate drops. Unity applies event-driven
MVP or bounded MVVM according to which of its two UI systems renders the
screen.

- **uGUI Event-Driven MVP**, which targets ***world-space UI overlays***
  (including virtual reality) lacking built-in data binding, restricts widget
  updates strictly to frames where state actually changes with zero per-frame
  polling.
  - **View Widgets (`Button` and `TMP_Text`)** act as the first point of
    contact through `Button.onClick` (`UnityEvent`) and expose imperative
    display properties such as `label.text`.
  - **Presenter (`MonoBehaviour`)** registers and unregisters named callbacks
    symmetrically in `OnEnable` and `OnDisable` so re-enabling a GameObject
    never leaks anonymous closures or fires duplicate click listeners.
  - **Domain Model (`BasketModel`)** stores `SelectedBasket` state and fires a
    C# `event Action<string>` push notification only when the value changes.
- **Unity 6 UI Toolkit Bounded MVVM**, which supplies ***native runtime
  binding*** via `[CreateProperty]` (`Unity.Properties`) and
  `VisualElement.dataSource`, mitigates default per-frame polling on volatile
  game state through two opt-in interfaces.
  - `IDataSourceViewHashProvider` exposes `GetViewHashCode()` so the binding
    system checks one version hash per source per update cycle and skips
    unchanged bindings.
  - `INotifyBindablePropertyChanged` pushes per-property `propertyChanged`
    events, and combining both interfaces holds notifications in a batch until
    the view hash increments.

The single block below implements uGUI event-driven MVP across `BasketModel`
and `BasketPresenter`. Storing `SelectedBasket` with a value-change guard
prevents redundant text writes, while initializing `_model` and detaching the
named `OnHedgeClicked` listener in `OnDisable` prevents null-reference crashes
and listener leaks.

```csharp
// Scripts/BasketModel.cs (Domain State + Push Event)
using System;

public class BasketModel
{
    public string SelectedBasket { get; private set; } = "CORE";
    public event Action<string> BasketChanged;

    public void Select(string name)
    {
        if (SelectedBasket == name) return;
        SelectedBasket = name;
        BasketChanged?.Invoke(name);
    }
}

// Scripts/BasketPresenter.cs (uGUI Event-Driven MVP -- zero frame polling)
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class BasketPresenter : MonoBehaviour
{
    [SerializeField] private Button hedgeButton;
    [SerializeField] private TMP_Text label;
    private readonly BasketModel _model = new();

    private void OnEnable()
    {
        hedgeButton.onClick.AddListener(OnHedgeClicked);
        _model.BasketChanged += OnBasketChanged;
        label.text = _model.SelectedBasket;
    }

    private void OnDisable()
    {
        hedgeButton.onClick.RemoveListener(OnHedgeClicked);
        _model.BasketChanged -= OnBasketChanged;
    }

    private void OnHedgeClicked() => _model.Select("HEDGE");
    private void OnBasketChanged(string name) => label.text = name;
}
```

### Server-Driven Thin Client -- Vaadin Flow (Java)

Enterprise Java teams can eliminate browser JavaScript state and REST
serialization by hosting the entire UI component tree inside the JVM server.
**Vaadin Flow** implements a **server-driven thin client**, which operates as a
***browser rendering proxy*** backed by standard Web Components.

- **Browser Thin Client**, which acts as the ***first user contact*** for
  browser clicks and typing, delegates application logic completely to the
  server.
  - **Web Component DOM** captures browser events and serializes them as JSON
    over HTTP POST to the server session.
  - **DOM Diff Receiver** applies component diffs returned in the JSON HTTP
    response (or pushed asynchronously over WebSocket or Server-Sent Events
    when `@Push` is enabled) to update the browser **DOM** (**D**ocument
    **O**bject **M**odel).
- **Server-Side JVM UI Tree**, which manages ***stateful Java components***
  inside `VaadinSession` (one `UI` tree per browser tab), coordinates
  validation and backend invocation entirely in Java.
  - **`@Route` Views and Layouts** compose reusable Java components such as
    `VerticalLayout`, `TextField`, and `Button`, reserving local Presenters
    only for complex views that resist further component decomposition.
  - **Buffered `Binder<T>` and Reactive Signals** validate form fields before
    calling backend Application Services directly as in-process Java methods,
    keeping database access strictly behind services. JavaBean forms use
    getter/setter bindings with `writeBeanIfValid`, whereas immutable Java
    `record` types use property-name bindings for all record components with
    `writeRecord`.

The single block below separates a mutable `BasketForm` JavaBean from the
immutable domain `PositionBasket` record so `new Binder<>()` binds explicit
method references without reflection overhead, validates required input, and
invokes `BasketService` in-process on save.

```java
// src/main/java/trade/BasketForm.java (Mutable Form Bean for Buffered Binder)
public class BasketForm {
    private String name;
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}

// src/main/java/trade/BasketView.java (Server-Side JVM Component Tree)
@Route("baskets")
public class BasketView extends VerticalLayout {
    private final TextField nameField = new TextField("Basket");
    private final Binder<BasketForm> binder = new Binder<>();

    public BasketView(BasketService service) {
        binder.forField(nameField)
            .asRequired("Basket name is required")
            .bind(BasketForm::getName, BasketForm::setName);

        Button save = new Button("Save", event -> {
            BasketForm form = new BasketForm();
            if (binder.writeBeanIfValid(form)) {
                service.saveName(form.getName()); // direct in-process call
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
> observable ViewModel of WPF or Android MVVM. Robert C. Martin's 2012 blog
> places abstract MVC Views inside Interface Adapters, whereas *Clean
> Architecture* (2017, Chapters 22-23) separates concrete UI rendering into an
> outer Humble Object at the Frameworks and Drivers boundary.

### VIPER and RIBs -- Swift

Composing Clean Architecture with Passive View MVP on iOS produced **VIPER**
(**V**iew, **I**nteractor, **P**resenter, **E**ntity, **R**outing) to prevent
Apple MVC's "Massive View Controller" bottleneck, where `UIViewController`
accumulated domain logic, display formatting, and screen navigation.

- **VIPER Screen Module**, which divides each screen into ***five
  protocol-separated roles*** to preserve unit testability and prevent **ARC**
  (**A**utomatic **R**eference **C**ounting) retain cycles.
  - `View` (`UIViewController` conforming to a passive `AnyObject` protocol)
    acts as the first point of contact for user taps and forwards raw events to
    `Presenter`.
  - `Interactor` and `Entity` own one UI-independent use case, manipulating
    `Entity` records through a data manager and returning plain response
    structures without leaking Entities or performing UI string formatting.
  - `Presenter` holds a `weak` reference to `View`, depends on `Interactor` and
    `Routing` exclusively via protocols, formats plain response data into
    display strings without importing UIKit, and commands `View`.
  - `Routing` (`Router` or Wireframe) executes concrete screen transitions such
    as presenting an order sheet so neither `View` nor `Presenter` instantiates
    destination view controllers.
- **RIBs** (**R**outer, **I**nteractor, **B**uilder), which inverts VIPER's
  screen-driven structure into a ***business-driven tree***, cleanly models
  viewless workflows such as authentication or session orchestration.
  - `Interactor` and `Router` form the runtime hierarchy, where business-logic
    `Interactor` nodes decide state transitions and humble `Router` nodes
    attach or detach child RIBs.
  - `Component` and `Builder` wire module dependencies, where `Component` owns
    and scopes DI dependencies and `Builder` acts as the DI-aware factory
    instantiating classes and child builders.
  - Optional `View` and `Presenter` leaves attach only when needed (`View` for
    visual RIBs only, and `Presenter` remains optional even on visual RIBs when
    the view controller conforms directly to `Presentable`).

The single block below shows protocol-decoupled VIPER in Swift.
`BasketInteractor` returns an unformatted `BasketResponse` behind
`BasketInteractorProtocol`, allowing `BasketPresenter` to be unit-tested with a
mock Interactor while keeping UI title formatting strictly inside `Presenter`
and holding `view` as `weak` to prevent retain cycles.

```swift
// BasketContracts.swift (Passive View, Interactor, and Router Protocols)
struct BasketResponse {
    let code: String
}

protocol BasketViewProtocol: AnyObject {
    func display(title: String)
}

protocol BasketInteractorProtocol {
    func loadBasket(id: String) -> BasketResponse
}

protocol BasketRouterProtocol: AnyObject {
    func openOrderSheet(for basketId: String)
}

// BasketInteractor.swift (Use Case Returning Plain Data -- no UIKit import)
final class BasketInteractor: BasketInteractorProtocol {
    func loadBasket(id: String) -> BasketResponse {
        return BasketResponse(code: id)
    }
}

// BasketPresenter.swift (Formats Display State and Coordinates Navigation)
final class BasketPresenter {
    weak var view: BasketViewProtocol?
    private let interactor: BasketInteractorProtocol
    private let router: BasketRouterProtocol

    init(interactor: BasketInteractorProtocol, router: BasketRouterProtocol) {
        self.interactor = interactor
        self.router = router
    }

    func didTapBasket(id: String) {
        let response = interactor.loadBasket(id: id)
        view?.display(title: "Basket \(response.code)")
        router.openOrderSheet(for: id)
    }
}
```

## Engineering Mechanics Comparison

The table below compares the four core presentation and state paradigms across
first user contact, reference topology, display sync mechanism, and primary
bottleneck. Server MVC trades client interactivity for stateless simplicity
(whereas client MVC suffers widget coupling), and Flux places a `Dispatcher`
before multiple Stores while Redux with React-Redux `useSelector` compares
immutable snapshots via strict `===`.

| Pattern | First User Contact | Reference Topology | Sync Mechanism | Primary Bottleneck |
| --- | --- | --- | --- | --- |
| Server MVC | Controller | Controller -> Model, View | Server HTML render | Full-page HTTP latency |
| Passive MVP | View widget | View <-> Presenter (contract) -> Model | Imperative contract | Interface boilerplate |
| MVVM | View control | View -> ViewModel -> Model | Declarative binding engine | Cascading 2-way updates |
| Flux / Redux | Component View | ViewA -> Action -> Store <- ViewB | Events / Redux `===` | Action / reducer ceremony |

> [!NOTE]
> Architectural roles, reference boundaries, and APIs were verified on
> 2026-12-06 against official sources
> ([Martin Fowler GUI Architectures](https://martinfowler.com/eaaDev/uiArchs.html),
> [Spring Web MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html),
> [Thymeleaf + Spring](https://www.thymeleaf.org/doc/tutorials/3.1/thymeleafspring.html),
> [GWT MVP](https://www.gwtproject.org/articles/mvp-architecture-2.html),
> [WPF Data Binding](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/data/),
> [MVVM Toolkit](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/),
> [React Context](https://react.dev/learn/passing-data-deeply-with-context),
> [Redux Toolkit](https://redux-toolkit.js.org/tutorials/quick-start),
> [Angular Components](https://angular.dev/guide/components),
> [NgRx SignalStore](https://ngrx.io/guide/signals/signal-store),
> [Unity 6 UI Toolkit](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-runtime-binding.html),
> [Vaadin Flow](https://vaadin.com/docs/latest/flow/what-is-flow),
> [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html),
> [objc.io VIPER](https://www.objc.io/issues/13-architecture/viper/),
> [Uber RIBs iOS](https://github.com/uber/ribs-ios),
> [Uber RIBs Wiki](https://github.com/uber/RIBs/wiki)).
