# UI and Application Architecture Lineage

Modern user-interface architectures did not evolve as a single linear chain in
which each new pattern replaced the previous one. Instead, screen-level
presentation patterns branched from **MVC** (**M**odel-**V**iew-**C**ontroller)
into **MVP** (**M**odel-**V**iew-**P**resenter) and **MVVM**
(**M**odel-**V**iew-**V**iew**M**odel), while modern web and mobile ecosystems
later introduced an orthogonal separation between **CBA**
(**C**omponent-**B**ased **A**rchitecture) for rendering and **UDF**
(**U**nidirectional **D**ata **F**low) for state management. Higher-level
frameworks and system architectures then compose these foundational pieces into
specialized runtime engines and application-wide modular boundaries.

## The MV* Presentation Family and Historical Lineage

Presentation architectures begin with the classic MV* triad separating domain
data, visual rendering, and interaction coordination. As UI toolkits shifted
from imperative widget manipulation toward declarative templates and
system-level observers, two distinct descendant paths branched out from
Smalltalk-80 MVC while server-side web development adapted MVC into a
request-response pipeline.

```mermaid
flowchart TB
    subgraph mvFamily["MV* Presentation Family"]
        mvc["Smalltalk-80 MVC (1979)"]
        webMvc["Server Web MVC<br/>(Rails, Spring MVC, ASP.NET Core)"]
        mvp["MVP (Taligent 1996)"]
        pv["Passive View (2006)"]
        sc["Supervising Controller (2006)"]
        appModel["Application Model"]
        presModel["Presentation Model (2004)"]
        mvvm["MVVM (WPF 2005)"]
    end

    subgraph udfFamily["Unidirectional State Paradigm"]
        flux["Flux (2014)"]
        mvi["MVI / Cycle.js (2014)"]
        redux["Redux / RTK (2015)"]
    end

    mvc -->|"request-response web"| webMvc
    mvc -->|"desktop decoupling"| mvp
    mvp -->|"dumb view contract"| pv
    mvp -->|"partial data binding"| sc
    mvc -->|"VisualWorks state model"| appModel
    appModel -->|"Fowler formalization"| presModel
    presModel -->|"XAML data binding"| mvvm

    flux -->|"single store and reducers"| redux
    mvi -.->|"prior art inspiration"| redux

    classDef klass fill:#EEF2FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    classDef component fill:#EFF6FF,stroke:#4F46E5,stroke-width:1px,color:#111;
    class mvc,webMvc,mvp,pv,sc,appModel,presModel,mvvm klass;
    class flux,mvi,redux component;
    style mvFamily fill:#EFF6FF,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
    style udfFamily fill:#F0FDFA,stroke:#0D9488,stroke-width:1px,stroke-dasharray:5 5,color:#111;
```

### Model-View-Controller (MVC)

Conceived by Trygve Reenskaug at Xerox PARC in 1978 and 1979 for Smalltalk,
MVC established the original split between domain state (Model), visual output
(View), and user input handling (Controller). In interactive desktop systems,
however, coupling rich widgets directly to both the Controller and Model made
automated UI testing difficult and tangled presentation logic across layers.

MVC remained dominant on the server by adapting into a **Front Controller**,
which provides a ***single request router***, paired with server-rendered HTML
views.

- The Model encapsulates domain entities and business rules rather than acting
  merely as a raw database wrapper.
- The Controller receives incoming HTTP requests, invokes domain services, and
  selects a response view.
- The View renders HTML from prepared model data and returns it to the browser,
  as practiced in Ruby on Rails (released in 2004), Spring Web MVC (March
  2004), and ASP.NET Core MVC.

> [!NOTE]
> Classic 1979 Smalltalk MVC allowed views to observe domain models directly
> inside per-widget pairs, whereas server-side frameworks implement Model 2
> request-response MVC. Django (developed starting in fall 2003, predating
> Rails) adopts an **MTV** (**M**odel-**T**emplate-**V**iew) naming convention
> where its URL dispatcher acts as the controller, its view selects data, and
> its template renders output.

### Model-View-Presenter (MVP)

In the 1990s, desktop toolkits branched off MVC into MVP (popularized by Dr.
Mike Potel's 1996 Taligent paper and refined by Dolphin Smalltalk in 2000) so
presentation logic could be tested independently of native windowing widgets.
In 2006, Martin Fowler split MVP into two concrete variants based on how much
synchronization remains in the view.

- **Supervising Controller**, which allows ***partial view binding***, lets the
  view handle straightforward data binding to the model while the Presenter
  coordinates user actions and complex screen logic.
- **Passive View**, which enforces a ***zero-logic view***, removes all model
  references from the view so the Presenter imperatively commands every visual
  change through a manually written interface contract.

Under Passive View, one user click follows an imperative command sequence from
start to finish. The View forwards the click to the Presenter, the Presenter
executes logic, and the Presenter explicitly invokes `view.showLoading(true)`,
`view.updateData(data)`, and `view.showLoading(false)` in order. Because every
visual state requires a dedicated contract method, large imperative UIs
accumulated substantial boilerplate.

In browser development, **GWT** (**G**oogle **W**eb **T**oolkit), launched in
May 2006, became MVP's most prominent web proponent. Teams paired Passive View
with browser-free **JRE** (**J**ava **R**untime **E**nvironment) unit tests so
screen logic ran in milliseconds without launching slow browser harnesses.

> [!NOTE]
> GWT did not mandate MVP out of the box in 2006. MVP became recommended GWT
> guidance after Ray Ryan's 2009 Google I/O presentation, followed by the
> optional Activities and Places library in GWT 2.1 (2010), which leaves view
> interfaces up to the developer.

### Model-View-ViewModel (MVVM)

The shift away from imperative MVP accelerated once UI platforms introduced
system-level implementation of the **Observer** pattern through **declarative
data binding**, which enables ***automatic view sync***. When a view can
subscribe to observable state streams and repaint itself, the Presenter no
longer needs a direct reference or manual contract to command widgets.

Introduced by Microsoft architect John Gossman in October 2005 for **WPF**
(**W**indows **P**resentation **F**oundation) and **XAML** (**E**xtensible
**A**pplication **M**arkup **L**anguage), MVVM specializes Martin Fowler's 2004
**Presentation Model**, which defines ***UI-independent screen state*** derived
from VisualWorks Smalltalk's Application Model.

- The Model holds UI-agnostic business data and domain rules.
- The ViewModel exposes observable state streams (such as
  `INotifyPropertyChanged` in .NET or `LiveData` and `StateFlow` on Android)
  and command handlers without referencing concrete UI controls.
- The View binds declaratively to ViewModel properties and repaints
  automatically, eliminating manual Passive View contract interfaces.

MVVM supports both one-way and two-way declarative data binding alongside
command bindings, rather than requiring two-way binding everywhere. In WPF,
most properties default to `OneWay` observation while editable form controls
such as `TextBox.Text` default to `TwoWay`. Across ecosystems, WPF paired with
`CommunityToolkit.Mvvm` and Prism anchored enterprise desktop software, Android
Architecture Components (1.0 stable in November 2017, unified into Android
Jetpack in May 2018) displaced MVP on mobile via `ViewModel`, Knockout.js
(2010) brought MVVM to early web browsers, and Vue 2 drew inspiration from
MVVM before Vue 3 shifted toward `createApp()` and the Composition API.

> [!NOTE]
> MVVM did not originate by simply deleting commands from MVP's Presenter.
> Primary records (Fowler's 2004 Presentation Model and Gossman's 2005 WPF
> announcement) place MVP and Presentation Model (MVVM) as parallel branches
> descending from MVC and Application Model, even though MVVM later displaced
> MVP in both .NET and Android ecosystems. On .NET, Laurent Bugnion archived
> the older MVVM Light Toolkit in September 2021 in favor of Microsoft's
> `CommunityToolkit.Mvvm`.

## Declarative Component UI and Unidirectional State Management

When web and mobile frameworks adopted component trees and declarative
rendering, architectural discussions often conflated two orthogonal concerns.
UI architecture governs how visual blocks are composed on screen, whereas state
management architecture governs how shared data moves across those blocks
without creating cascading update loops.

### Component-Based Architecture and the Prop Drilling Problem

Instead of pairing one large HTML document with one monolithic script, modern
UI frameworks (React, Angular, Vue, Jetpack Compose, and SwiftUI) assemble
interfaces from nested, reusable **Components**, which form ***isolated UI
blocks*** arranged into a component tree (such as a `ProfileScreen` composing a
`Navbar` and a `Button`). Under declarative rendering, the interface acts as a
projection of state, commonly written as `UI = f(state)`.

Component isolation improves visual reuse, yet sharing state across distant
branches introduces **prop drilling**, which forces ***intermediate parameter
forwarding***. In a shopping cart screen where `ProductList` sits on the left
and `CartIcon` sits in the top-right header, clicking an add action inside
`ProductList` cannot notify `CartIcon` directly without lifting shared state to
a common ancestor and passing props down through every intermediate layer.

Declarative rendering does not eliminate screen-level state holders across all
ecosystems. Each platform resolves shared state according to its own runtime
primitives before introducing an external global store.

- React encourages component composition and React Context for avoiding deep
  prop chains before reaching for external client stores.
- Jetpack Compose pairs declarative composables with Android Jetpack
  `ViewModel` and Kotlin `StateFlow` as its standard screen-level state holder.
- Angular combines component classes, injectable services, and reactive Signals
  for local and shared state.
- SwiftUI relies on the Observation framework (`@Observable`, `@State`,
  `@Binding`, `@Environment`) with either direct model objects or `@Observable`
  ViewModels.

### Flux and Redux (Unidirectional Data Flow)

As large web interfaces scaled, unconstrained two-way data binding across
interconnected models produced cascading mutations, race conditions, and
hard-to-trace defects such as Facebook's recurring unread chat counter bug. At
F8 in April 2014 (published on the React blog in May 2014), Facebook introduced
**Flux**, which abandoned bidirectional MV* synchronization in favor of UDF so
every update moves along one strict cycle from action to state to view.

Flux organized state across multiple independent stores coordinated by a
singleton `Dispatcher`. In May 2015, Dan Abramov and Andrew Clark created
**Redux**, drawing from both Flux and The Elm Architecture to streamline the
cycle into a single immutable store updated by pure functions.

- A user interaction dispatches a plain **Action**, which describes ***an
  update event***, rather than mutating shared state directly.
- Pure **Reducers**, which compute ***immutable state transitions***, take the
  previous state and the action to return a new state snapshot without side
  effects.
- Subscribed UI components receive the updated snapshot and re-render strictly
  from top to bottom.

Modern Redux standardizes on **RTK** (**R**edux **T**ool**k**it) to eliminate
hand-written action constants and reducer boilerplate. Across the broader
frontend ecosystem, lighter stores have also emerged alongside Flux and Redux.
In React, **Zustand** provides a minimal hook-based client store without action
ceremony, overtaking `@reduxjs/toolkit` in npm downloads during mid-2024 and
core `redux` in April 2026. In Vue, **Pinia** replaced maintenance-mode Vuex as
the standard store by dropping the `mutations` layer in favor of direct state
updates, actions, and Composition-API setup stores.

> [!NOTE]
> Meta archived the original Flux repository (`facebookarchive/flux`, final
> release `4.0.4` in March 2023) and points developers toward Redux, MobX,
> Zustand, or Jotai. Weekly npm download counts reflect aggregate continuous
> integration and project installations rather than greenfield adoption alone,
> and roughly one third of React developers rely on built-in hooks, Context,
> and server-state caches without any external client store.

### Model-View-Intent (MVI)

**MVI** (**M**odel-**V**iew-**I**ntent) applies strict UDF through continuous
reactive streams rather than imperative store dispatches. Created by Andre
Staltz in November 2014 and formalized in **Cycle.js** (initially using RxJS
Observables and later `xstream`), MVI predated Redux by six months and was
credited in Redux's own prior-art documentation.

- **Intent** translates raw user events into a stream of domain actions.
- **Model** folds the intent stream into a stream of immutable state snapshots,
  scoped fractally per component or screen rather than forced into one global
  store.
- **View** projects the state stream into visual output and feeds new **DOM**
  (**D**ocument **O**bject **M**odel) events back into Intent.

While Cycle.js remained a niche theoretical web framework, MVI gained lasting
traction on Android. Early Java adoption via Hannes Dorfmann's Mosby (now
unmaintained since 2018) evolved into Kotlin Coroutine frameworks such as
Airbnb's **Mavericks** (formerly MvRx) and Kotlin Multiplatform's **Orbit
MVI**, alongside native Jetpack Compose screens built with `ViewModel`, sealed
UI actions, and `StateFlow`.

### Hybrid Framework Composition in Modern Stacks

Production frameworks rarely adhere to a single pure pattern across every scope
of an application. Instead, they compose component trees at the structural
level with reactive local state and optional centralized stores at the data
level.

- Angular structures the interface as a component tree whose template bindings
  are one-way by default (`{{ }}`, `[prop]`, and `(event)`), reserving two-way
  syntax `[()]` and `model()` as explicit opt-ins for form controls.
- Within an individual Angular component, the TypeScript class and HTML
  template are logically equivalent to an implicit ViewModel paired with a
  View, backed by injectable Services and Signals through **DI**
  (**D**ependency **I**njection).
- When enterprise Angular codebases require strict global state contracts,
  teams optionally adopt **NgRx**, a multi-package platform combining
  Redux-inspired `@ngrx/store` (powered by RxJS and `@ngrx/effects`) with
  `@ngrx/component-store` and `@ngrx/signals` (`SignalStore`), which serves as
  the current NgRx default for feature and local state.

> [!NOTE]
> Angular's documentation models an application as a tree of components and
> Signals without describing Angular as MVVM, and NgRx is officially described
> as inspired by Redux rather than a literal clone. Describing local Angular
> components as implicit MVVM and global NgRx state as Redux-style UDF is a
> community convention clarifying how both scopes combine.

## Domain-Specific Framework Compositions

Outside standard browser **SPA** (**S**ingle-**P**age **A**pplication)
frameworks, specialized runtimes compose MVP, MVVM, component trees, and
reactive signals differently to match real-time rendering loops or server-hosted
UI state.

### Real-Time Game UI in Unity (uGUI MVP to Unity 6 UI Toolkit MVVM)

In real-time games, UI updates share a strict frame budget alongside physics
and rendering loops, making uncontrolled per-frame binding overhead costly.
Unity's two UI systems reflect the exact trade-off between imperative MVP and
bounded declarative MVVM.

- **uGUI** lacks built-in data binding and remains used for world-space 3D UI,
  virtual reality, and custom shader effects. Unity architectures commonly pair uGUI with
  MVP, where a `MonoBehaviour` Presenter subscribes to C# domain events (such
  as `Health.HealthChanged`) and imperatively updates `Slider` and `Text`
  controls, optionally extracting a Passive View interface for unit tests.
- **UI Toolkit** in Unity 6 (`6000.0`) adds native runtime data binding via
  `Unity.Properties` (`[CreateProperty]`), `VisualElement.dataSource`, and
  `DataBinding` (supporting `TwoWay`, `ToTarget`, `ToSource`, and
  `ToTargetOnce` modes), bringing MVVM directly alongside MVP in Unity's
  architecture patterns.
- Because default UI Toolkit bindings poll every frame, Unity 6 provides
  opt-in **`IDataSourceViewHashProvider`** for version-hashed buffered updates
  and **`INotifyBindablePropertyChanged`** for event-driven notifications to
  keep frame times predictable under volatile game state.

### Server-Driven Thin-Client UI in Vaadin Flow

In enterprise Java, **Vaadin Flow** builds web interfaces entirely in
server-side Java while running a **server-driven thin client**, which uses a
***browser rendering proxy*** over standard Web Components. Although its Java
API resembles desktop toolkits such as Swing or JavaFX, UI state resides on the
JVM server inside a `VaadinSession` (one `UI` component tree per browser tab)
and synchronizes DOM diffs and events via JSON over HTTP POST or server push.

- Earlier Vaadin 7 and 8 releases compiled Java widgets via GWT and frequently
  paired `FieldGroup` with three-file Passive View MVP.
- Modern Vaadin Flow favors component composition through `@Route` views,
  type-safe buffered form binding via `Binder<T>`, and reactive Signals
  (`ValueSignal`, `ListSignal`, `Signal.computed`) for automatic UI updates.
- Views invoke backend Application Services directly as in-process Java calls
  without REST serialization, keeping database access strictly behind the
  Application Layer rather than inside a Presenter.

> [!NOTE]
> Vaadin's own architectural guidance discourages defaulting to three-file MVP
> frameworks in Vaadin Flow, recommending component decomposition first and
> introducing a local Presenter only when a single complex view cannot be split
> further.

## Application-Wide System Architectures

At the highest abstraction layer, system-wide architectures govern dependency
direction across business policies, use cases, navigation, and delivery
mechanisms. Rather than replacing screen-level triads, these architectures
embed lower-level primitives such as **DIP** (**D**ependency **I**nversion
**P**rinciple), Passive View Presenters, **DTO** (**D**ata **T**ransfer
**O**bject) boundaries, and DI containers inside strict modular rings.

### Clean Architecture (Concentric Rings and Presenter Boundaries)

Formalized by Robert C. Martin in his August 2012 blog post and 2017 book,
**Clean Architecture** organizes a software system into four concentric rings
(Entities, Use Cases, Interface Adapters, and Frameworks and Drivers) governed
by the **Dependency Rule**, which mandates ***strictly inward dependencies***.
Inner business policies never import outer UI frameworks, databases, or web
servers.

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

Across the Interface Adapters boundary, runtime control crosses outward while
source-code dependencies point inward through interfaces.

- The Controller packages raw request input into a plain `InputData` structure
  and calls the inner `InputBoundary` implemented by the Use Case Interactor.
- After orchestrating Entities, the Interactor passes raw `OutputData` through
  an inner `OutputBoundary` interface implemented by an outer Presenter via
  DIP.
- The Presenter converts raw domain values (such as dates and currency amounts)
  into a `ViewModel` **POJO** (**P**lain **O**ld **J**ava **O**bject) holding
  formatted strings, labels, and boolean enabled flags.
- The View acts as a **Humble Object**, which performs ***zero formatting
  logic*** and simply copies fields from the `ViewModel` onto the screen or
  HTML output.

> [!NOTE]
> Clean Architecture's `ViewModel` (detailed in Chapters 22 and 23 of the 2017
> book) is a passive formatted DTO produced by a Presenter. It is not logically
> equivalent to the stateful, observable, command-exposing ViewModel of WPF or
> Android MVVM.

### VIPER (Clean Architecture Plus Passive View MVP on iOS)

Published by Jeff Gilbert and Conrad Stoll of Mutual Mobile in *objc.io* Issue
13 (June 2014), **VIPER** (**V**iew, **I**nteractor, **P**resenter, **E**ntity,
**R**outing) applies Clean Architecture to iOS applications to prevent Apple
MVC's "Massive View Controller" problem, where `UIViewController` accumulates
business rules, formatting, and navigation.

- **Entity** holds plain domain model objects manipulated exclusively by the
  Interactor and never passed directly to the Presenter.
- **Interactor** executes a single UI-independent use case and coordinates data
  stores.
- **Presenter** reacts to user events, invokes the Interactor, formats plain
  display data without importing UIKit widgets, and drives the View.
- **View** exposes a passive protocol conformed to by `UIViewController`,
  implementing Passive View MVP semantics at the screen boundary.
- **Routing** coordinates navigation transitions jointly between the Presenter
  (deciding when to navigate) and a **Wireframe** (later commonly called a
  **Router**) owning `UIViewController` transitions.

### RIBs (Business-Logic-Driven Evolution Beyond VIPER)

When scaling mobile teams across iOS and Android, Uber evaluated VIPER during
its 2016 Rider application rewrite and identified structural limits in
view-driven trees. Because VIPER anchors module hierarchies to views, deep
business-state flows that lack a screen (such as background authentication or
trip-state coordination) were awkward to represent and remained coupled to iOS
conventions.

Uber therefore derived **RIBs** (**R**outer, **I**nteractor, **B**uilder), a
cross-platform architecture in which business logic drives the application tree
rather than view hierarchies.

- **Interactor** owns business logic, reactive stream subscriptions, and
  routing decisions for one logical state node.
- **Router** acts as a humble navigation coordinator that attaches and detaches
  child RIBs cleanly.
- **Builder** wires dependency injection components for each node, while `View`
  and `Presenter` become optional attachments present only for nodes that
  render UI.

> [!NOTE]
> Although informal blogs often cite Uber and Pinterest as VIPER adopters,
> primary engineering records show Uber explicitly moved beyond VIPER to
> open-source RIBs, while Pinterest's documented iOS re-architecture centered on
> AsyncDisplayKit (Texture) for off-main-thread rendering paired with Plank
> immutable models.

## Iconic Pattern Representatives and 2026 Ecosystem Status

The four foundational presentation and state patterns each retain an iconic
historical representative whose 2026 operational reality spans active backend
and enterprise stacks through legacy maintenance. In the .NET ecosystem, WPF
runs on `.NET 10` **LTS** (**L**ong-**T**erm **S**upport) and `.NET 11` **STS**
(**S**tandard-**T**erm **S**upport) alongside `CommunityToolkit.Mvvm` `8.4.2`,
while Ruby on Rails continues powering large production platforms such as
Shopify, GitHub, and Basecamp. The table below summarizes verified status as of
December 2026.

| Pattern | Iconic Representative | 2026 Verified Status |
| --- | --- | --- |
| MVC | Ruby on Rails | Active backend titan at `8.1.4.1` (Nov 2026 patch for Oct 2025 `8.1.0`) |
| MVP | GWT | Legacy maintenance at `2.13.1` (Jun 2026), rarely chosen for new apps |
| MVVM | WPF (.NET / C#) | Active enterprise desktop on `.NET 10` LTS and `.NET 11` STS |
| Flux and Redux | Redux / RTK | Active enterprise via `@reduxjs/toolkit` `2.16.0`, `zustand` `5.1.0` leads npm |

For practical architecture selection, server-side MVC (Rails, Spring Web MVC,
ASP.NET Core MVC), declarative component trees with reactive state or implicit
MVVM (Angular, React, Vue, WPF, Jetpack Compose, SwiftUI), and unidirectional
stores (RTK, Zustand, Pinia, NgRx `SignalStore`) remain directly applicable to
new systems. Classic imperative MVP is primarily useful for maintaining legacy
codebases (such as GWT and Unity uGUI) or understanding the Presenter role
inside Clean Architecture and VIPER.

> [!NOTE]
> MVI's pioneer **Cycle.js** remains a niche web tool, whereas its reactive UDF
> concepts live on in Android via **Mavericks** (`3.1.1`), **Orbit MVI**
> (`12.0.1`), and native Jetpack Compose with `ViewModel` and `StateFlow`.
> Release versions, support windows (`.NET 9` reached end of support on
> 2026-11-10 alongside `.NET 11` general availability), and adoption figures
> were verified against official documentation and package registries on
> 2026-12-06 ([Martin Fowler GUI Architectures](https://martinfowler.com/eaaDev/uiArchs.html),
> [Ruby on Rails Releases](https://rubyonrails.org/2026/11/4/Rails-8.0.5.2-and-8.1.4.1-have-been-released),
> [GWT Release Notes](https://www.gwtproject.org/release-notes.html),
> [.NET Support Policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core),
> [WPF Data Binding](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/data/),
> [Android Architecture Guide](https://developer.android.com/topic/architecture),
> [Redux Prior Art](https://redux.js.org/understanding/history-and-design/prior-art),
> [Angular Components](https://angular.dev/guide/components),
> [NgRx Store](https://ngrx.io/guide/store),
> [Pinia Introduction](https://pinia.vuejs.org/introduction.html),
> [Unity 6 UI Toolkit Binding](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-runtime-binding.html),
> [Vaadin Flow Architecture](https://vaadin.com/docs/latest/flow/what-is-flow),
> [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html),
> [objc.io VIPER](https://www.objc.io/issues/13-architecture/viper/),
> [Uber RIBs](https://github.com/uber/RIBs)).
