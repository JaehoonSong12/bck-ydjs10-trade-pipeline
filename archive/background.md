# UI and Application Architecture Patterns

User-interface architectures evolved to solve recurring structural bottlenecks
rather than to replace one another linearly. Screen-level presentation patterns
branched from **MVC** (**M**odel-**V**iew-**C**ontroller) into **MVP**
(**M**odel-**V**iew-**P**resenter) and **MVVM**
(**M**odel-**V**iew-**V**iew**M**odel), modern web and mobile stacks separated
**CBA** (**C**omponent-**B**ased **A**rchitecture) from **UDF**
(**U**nidirectional **D**ata **F**low) state management, and system-wide
architectures later composed these primitives into modular application rings.
Each section below progresses from foundational screen patterns up to
application-wide designs, illustrating the same `PositionBasket` workflow with
each pattern's most iconic framework.

## The MV* Presentation Family

The MV* triad separates domain data, visual rendering, and user interaction. As
UI platforms shifted from server-rendered pages and imperative widgets toward
declarative data binding, two client-side branches emerged alongside server
MVC.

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

Server-side MVC separates business rules, HTTP request routing, and HTML
rendering behind a **Front Controller**, which provides a ***single request
router*** (`DispatcherServlet` in Spring Web MVC).

- **Motivation** - Keep database queries and domain rules out of HTML templates
  so each HTTP request produces a clean, server-rendered response.
- **Bottleneck** - On highly interactive client screens, coupling widgets
  directly to both the Controller and the Model tangles UI logic and blocks
  automated unit testing.

```java
// src/main/java/trade/PositionBasket.java (Model)
public record PositionBasket(String id, String name) {}

// src/main/java/trade/BasketController.java (Controller)
@Controller
public class BasketController {
    private final BasketService basketService;

    public BasketController(BasketService basketService) {
        this.basketService = basketService;
    }

    @GetMapping("/baskets")
    public String listBaskets(Model model) {
        model.addAttribute("baskets", basketService.findActive());
        return "baskets"; // ViewResolver resolves templates/baskets.html
    }
}

// src/main/resources/templates/baskets.html (Thymeleaf View)
// <ul>
//   <li th:each="basket : ${baskets}" th:text="${basket.name}"></li>
// </ul>
```

> [!NOTE]
> Classic desktop MVC let views observe models directly, whereas web frameworks
> such as Java Spring Web MVC, ASP.NET Core MVC, and Ruby on Rails apply
> request-response MVC. Django follows the same model under **MTV**
> (**M**odel-**T**emplate-**V**iew) naming.

### MVP -- Google Web Toolkit (GWT)

MVP isolates presentation logic from UI toolkits by introducing a **Passive
View**, which enforces a ***zero-logic view*** hidden behind a plain interface
contract.

- **Motivation** - Test screen logic in a plain **JRE** (**J**ava **R**untime
  **E**nvironment) without launching slow browser harnesses, a practice made
  iconic by **GWT** (**G**oogle **W**eb **T**oolkit).
- **Bottleneck** - Because the View cannot observe data, the Presenter must
  issue every visual change imperatively through contract methods, producing
  heavy interface boilerplate.

```java
// src/trade/BasketView.java (Passive View Contract)
public interface BasketView {
    void setLoading(boolean loading);
    void showBaskets(List<String> names);
}

// src/trade/BasketPresenter.java (Presenter)
public class BasketPresenter {
    private final BasketView view;
    private final BasketRepo repo;

    public BasketPresenter(BasketView view, BasketRepo repo) {
        this.view = view;
        this.repo = repo;
    }

    public void onLoadClicked() {
        view.setLoading(true);
        List<String> names = repo.findActiveNames();
        view.showBaskets(names);
        view.setLoading(false);
    }
}

// src/trade/BasketViewImpl.java (GWT Widget Implementation)
public class BasketViewImpl extends Composite implements BasketView {
    public void setLoading(boolean loading) { spinner.setVisible(loading); }
    public void showBaskets(List<String> names) { listBox.setItems(names); }
}
```

> [!NOTE]
> Martin Fowler separated MVP into Passive View (shown above) and Supervising
> Controller (allowing partial view data binding). GWT promoted MVP as optional
> best-practice guidance rather than enforcing a mandatory View base class.

### MVVM -- WPF (.NET)

MVVM removes MVP's manual view contracts by relying on system-level **Observer**
support through **declarative data binding**, which enables ***automatic view
sync***.

- **Motivation** - Drop the Presenter's reference to the View so the ViewModel
  exposes observable properties and commands while the **XAML** (**E**xtensible
  **A**pplication **M**arkup **L**anguage) view repaints itself automatically,
  the founding design of **WPF** (**W**indows **P**resentation **F**oundation).
- **Bottleneck** - Unconstrained two-way bindings across shared mutable models
  can trigger cascading updates and subtle ordering bugs as screens grow.

```csharp
// ViewModels/BasketViewModel.cs (ViewModel with CommunityToolkit.Mvvm)
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;

public partial class BasketViewModel : ObservableObject
{
    [ObservableProperty]
    private bool _isLoading;

    [ObservableProperty]
    private string _selectedBasket = "CORE";

    [RelayCommand]
    private void SelectBasket(string name)
    {
        SelectedBasket = name;
    }
}

// Views/BasketView.xaml (Declarative View -- OneWay display, TwoWay input)
// <StackPanel>
//   <TextBlock Text="{Binding SelectedBasket, Mode=OneWay}" />
//   <TextBox Text="{Binding SelectedBasket, Mode=TwoWay}" />
//   <Button Content="Pick Hedge"
//           Command="{Binding SelectBasketCommand}"
//           CommandParameter="HEDGE" />
// </StackPanel>
```

> [!NOTE]
> MVVM specialized Martin Fowler's Presentation Model (from Smalltalk's
> Application Model) rather than simply removing commands from MVP, and it
> supports both `OneWay` (default for most WPF properties) and `TwoWay`
> (default for editable inputs) bindings. `CommunityToolkit.Mvvm` is the active
> Microsoft successor to the archived MVVM Light Toolkit.

## Component UI and Unidirectional State Management

Modern web and mobile applications separate two orthogonal concerns that are
often confused. UI architecture defines how screens are assembled visually,
while state management architecture defines how shared data moves predictably
across isolated components.

### Component-Based Architecture and Prop Drilling

Instead of controlling one large document from one script, CBA builds screens
as nested trees of self-contained **Components**, which form ***isolated UI
blocks*** projecting state declaratively (`UI = f(state)`).

- **Motivation** - Encapsulate markup, styles, and local interaction inside
  reusable blocks such as `BasketList` and `HeaderBadge`.
- **Bottleneck** - Sharing state between distant siblings forces **prop
  drilling**, which requires ***intermediate parameter forwarding*** up to a
  common ancestor and back down through unrelated layers.

Declarative rendering does not eliminate screen-level state holders. React uses
composition and Context before adding external stores, Jetpack Compose pairs
composables with Android `ViewModel` and `StateFlow`, Angular pairs component
classes with injectable Services and Signals, and SwiftUI uses `@Observable`
models.

### Flux and Redux (Unidirectional Data Flow) -- Redux Toolkit (React)

Flux and Redux reject bidirectional MV* mutation loops and solve prop drilling
by moving shared state into a single immutable store driven strictly from
**Action** to **Reducer** to **State** to **View**.

- **Motivation** - Guarantee predictable updates through pure **Reducers**,
  which compute ***immutable state transitions***, while letting any subscribed
  component read shared state without prop drilling.
- **Trade-off** - Centralizing every piece of UI state adds action and slice
  ceremony, so **RTK** (**R**edux **T**ool**k**it) is reserved for complex
  shared workflows while lighter stores such as Zustand or Pinia cover simpler
  client state.

```tsx
// src/store/basketSlice.ts (Immutable Store Slice)
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

const basketSlice = createSlice({
  name: 'basket',
  initialState: { selectedId: 'CORE', count: 1 },
  reducers: {
    selectBasket(state, action: PayloadAction<string>) {
      state.selectedId = action.payload;
      state.count += 1;
    },
  },
});
export const { selectBasket } = basketSlice.actions;

// src/ui/BasketList.tsx (Dispatches Action)
import { useDispatch } from 'react-redux';
export function BasketList() {
  const dispatch = useDispatch();
  return (
    <button onClick={() => dispatch(selectBasket('HEDGE'))}>
      Select Hedge
    </button>
  );
}

// src/ui/HeaderBadge.tsx (Reads Store Directly -- Zero Prop Drilling)
import { useSelector } from 'react-redux';
export function HeaderBadge() {
  const selected = useSelector((s: RootState) => s.basket.selectedId);
  return <span>Active {selected}</span>;
}
```

> [!NOTE]
> Flux used multiple stores coordinated by a singleton `Dispatcher` (now
> archived), whereas Redux combined Flux with The Elm Architecture into one
> immutable store. **MVI** (**M**odel-**V**iew-**I**ntent), pioneered in
> Cycle.js ahead of Redux, applies the same UDF cycle via reactive streams and
> remains active on Android through Mavericks, Orbit MVI, and native Compose
> `StateFlow`.

### Hybrid Framework Composition -- Angular with Signals and NgRx

Modern frameworks often combine CBA with reactive local state and opt-in global
stores rather than forcing one pattern at every scale.

- **Motivation** - Keep local components lightweight with one-way declarative
  bindings (`[prop]`, `(event)`) and **DI** (**D**ependency **I**njection)
  Services, then scale up to **NgRx** (`SignalStore` or Redux-inspired
  `@ngrx/store`) when cross-feature state contracts are needed.

```ts
// src/app/trade/basket.store.ts (NgRx SignalStore)
import { patchState, signalStore, withMethods, withState } from '@ngrx/signals';

export const BasketStore = signalStore(
  { providedIn: 'root' },
  withState({ selectedId: 'CORE' }),
  withMethods((store) => ({
    select(id: string) {
      patchState(store, { selectedId: id });
    },
  }))
);

// src/app/trade/basket-list.ts (Component Using Store)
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
> Angular defines apps as a tree of components and Signals rather than MVVM. By
> community convention, one component is logically equivalent to an implicit
> ViewModel plus a View, and NgRx provides Redux-inspired global state or
> Signal-native feature stores.

## Domain-Specific Runtime Compositions

Outside browser **SPA** (**S**ingle-**P**age **A**pplication) frameworks,
specialized runtimes compose MVP, MVVM, and component trees around strict frame
budgets or server-owned UI trees.

### Real-Time Game UI -- Unity (C#)

Game UI shares a real-time frame budget with physics and rendering, making
unbounded per-frame polling expensive.

- **Motivation** - Legacy **uGUI** lacks built-in binding and favors
  event-driven MVP so a Presenter pushes UI changes only when domain events
  fire. Unity 6 **UI Toolkit** adds runtime data binding (`[CreateProperty]`)
  for MVVM, paired with opt-in `IDataSourceViewHashProvider` or
  `INotifyBindablePropertyChanged` to bound per-frame overhead.

```csharp
// Scripts/BasketModel.cs (Domain Event Source)
public class BasketModel
{
    public event Action<string> BasketChanged;
    public void Select(string name) => BasketChanged?.Invoke(name);
}

// Scripts/BasketPresenter.cs (uGUI Event-Driven MVP)
public class BasketPresenter : MonoBehaviour
{
    [SerializeField] private TMP_Text label;
    private BasketModel _model;

    private void OnEnable() => _model.BasketChanged += OnBasketChanged;
    private void OnDisable() => _model.BasketChanged -= OnBasketChanged;
    private void OnBasketChanged(string name) => label.text = name;
}
```

### Server-Driven Thin Client -- Vaadin Flow (Java)

Enterprise Java teams can avoid client-side JavaScript and REST serialization
by hosting the UI component tree on the JVM server while browser Web Components
act as a **server-driven thin client**, which operates as a ***browser
rendering proxy***.

- **Motivation** - Invoke backend Java services directly inside `@Route`
  component views using type-safe buffered `Binder<T>` or reactive Signals,
  introducing a local Presenter only when a single complex view cannot be
  decomposed further.

```java
// src/main/java/trade/BasketView.java (Vaadin Flow Server-Side View)
@Route("baskets")
public class BasketView extends VerticalLayout {
    private final TextField nameField = new TextField("Basket");
    private final Binder<PositionBasket> binder = new Binder<>(PositionBasket.class);

    public BasketView(BasketService service) {
        binder.bind(nameField, PositionBasket::getName, PositionBasket::setName);
        Button save = new Button("Save", e -> {
            PositionBasket basket = new PositionBasket();
            if (binder.writeBeanIfValid(basket)) {
                service.save(basket);
            }
        });
        add(nameField, save);
    }
}
```

## Application-Wide System Architectures

At the highest abstraction layer, system architectures govern dependency
direction across business policies, use cases, routing, and UI frameworks by
composing **DIP** (**D**ependency **I**nversion **P**rinciple), Passive View
Presenters, and **DTO** (**D**ata **T**ransfer **O**bject) boundaries.

### Clean Architecture -- Java

Clean Architecture isolates core business rules inside concentric rings
governed by the **Dependency Rule**, which mandates ***strictly inward
dependencies***. Inner Use Cases never import outer UI frameworks, databases,
or web servers.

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

- **Motivation** - Keep domain logic testable and independent of delivery
  channels by having the Interactor push raw data through an inner
  `OutputBoundary` interface to an outer Presenter, which builds a passive
  formatted `ViewModel` DTO for a **Humble Object**, which performs ***zero
  formatting logic***.

```java
// usecase/SelectBasketOutputBoundary.java (Inner Ring Port)
public interface SelectBasketOutputBoundary {
    void present(String basketName, boolean executable);
}

// usecase/SelectBasketInteractor.java (Use Case -- Depends Only Inward)
public class SelectBasketInteractor {
    private final SelectBasketOutputBoundary output;

    public SelectBasketInteractor(SelectBasketOutputBoundary output) {
        this.output = output;
    }

    public void execute(PositionBasket basket) {
        output.present(basket.name(), basket.riskLimit() > 0);
    }
}

// adapter/BasketPresenter.java (Outer Ring -- Implements Inner Port via DIP)
public record BasketViewModel(String title, boolean actionEnabled) {}

public class BasketPresenter implements SelectBasketOutputBoundary {
    private BasketViewModel viewModel;

    public void present(String basketName, boolean executable) {
        this.viewModel = new BasketViewModel(basketName.toUpperCase(), executable);
    }
}
```

> [!NOTE]
> Clean Architecture's `ViewModel` is a passive formatted DTO of strings and
> flags produced by a Presenter. It is not logically equivalent to the
> stateful, observable ViewModel of WPF or Android MVVM.

### VIPER and RIBs -- Swift

**VIPER** (**V**iew, **I**nteractor, **P**resenter, **E**ntity, **R**outing)
composes Clean Architecture with Passive View MVP on iOS to eliminate "Massive
View Controller" (`UIViewController` accumulating business, formatting, and
navigation code).

- **Motivation (VIPER)** - Isolate entities inside an `Interactor`, format
  output inside a UIKit-free `Presenter`, drive a passive `View` protocol, and
  isolate transitions inside a `Router` (Wireframe).
- **Evolution to RIBs** - Because VIPER anchors module trees to screens,
  viewless business flows become awkward. **RIBs** (**R**outer, **I**nteractor,
  **B**uilder) inverts the hierarchy so business-logic Interactors drive the
  tree and `View` and `Presenter` become optional attachments.

```swift
// BasketContracts.swift (Passive View and Routing Protocols)
protocol BasketViewProtocol: AnyObject {
    func display(title: String)
}
protocol BasketRouterProtocol {
    func openOrderSheet(for basketId: String)
}

// BasketInteractor.swift (Use Case Holding Entities)
final class BasketInteractor {
    func loadTitle(for id: String) -> String { return "Basket " + id }
}

// BasketPresenter.swift (Coordinates Interactor, View, and Router)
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

## Iconic Pattern Summary

The table below distills the four core presentation and state patterns by the
bottleneck each solved, its iconic representative, and its modern role.

| Pattern | Core Motivation | Iconic Representative | Modern Role |
| --- | --- | --- | --- |
| MVC | Separate server routing, model, and HTML view | Java Spring MVC | Active backend standard |
| MVP | Decouple imperative UI for browser-free tests | GWT | Legacy apps and Clean/VIPER layers |
| MVVM | Remove view contracts via declarative binding | WPF (.NET) | Active desktop and UI model |
| Flux and Redux | Prevent cascading loops and prop drilling | Redux Toolkit | Enterprise store beside Zustand |

> [!NOTE]
> Architectural roles, APIs, and modern status were verified on 2026-12-06
> against official sources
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
