# Maleric MVP

A small Unity package for structuring a game with the Model-View-Presenter pattern.
It gives you a router, a scene-aware state machine, presenters, views, observable
models and a simple service locator, so a project can be split into clear pieces
that several people can work on at the same time.

Written in 2021–2022 (first commit August 2021, last commit March 2022).

## What's inside

| Area | Types | What it does |
| --- | --- | --- |
| Router | `ARouter`, `Kickstarter` | The only `MonoBehaviour` you need in a scene. Owns the state machine and the services, survives scene loads, and picks the starting state from the open scene. |
| States | `AState`, `ALoadState`, `StateMachine` | A state groups the presenters of one part of the game (menu, gameplay, settings) and is tied to a scene. Moving to a state in another scene loads that scene asynchronously through a load state. |
| Presenters | `Presenter`, `Presenter<TView>`, `Presenter<TView, TModel>`, `PrefabPresenter` | Find or spawn views, link them to models, and handle setup, visibility, interactivity and back navigation. |
| Views | `UIView`, `GameObjectView`, `IView<T>`, `IModelView<T>` | `UIView` toggles a `Canvas`, `CanvasGroup` and `GraphicRaycaster`. Views that implement `IView<T>` get `OnModelChange` calls. |
| Models | `IModel`, `Interactor<T>`, `ObservableData<T>`, `ObservableListData<T>` | Models raise `OnModelChange`; the interactor forwards changes to the linked view. |
| Services | `ServiceLocator`, `IService`, `ADependedService` | Register services once in the router and get them in every state. Services can wait for their dependencies to be ready, and mutual dependencies are reported in the editor. |
| Helpers | `CollectionExtensions`, `InstanceExtension` | `Random()` and `Shuffle()` for collections, and spawning prefabs from `Resources`. |

## Installation

In Unity, open **Window > Package Manager**, click **+**, choose
**Add package from git URL** and enter:

```
https://github.com/maleric2/mvp.git
```

Or add it to `Packages/manifest.json`:

```json
{
  "dependencies": {
    "hr.maleric.mvp": "https://github.com/maleric2/mvp.git"
  }
}
```

The code uses C# 8 syntax (access modifiers on interface members), so use
Unity 2020.2 or newer.

## How it fits together

```
Router (MonoBehaviour, one per game)
 ├─ ServiceLocator  -> services shared by all states
 └─ StateMachine
     ├─ MainMenuState  (scene "Menu")
     │    └─ MainMenuPresenter -> MainMenuView <- MainMenuModel
     ├─ GameState      (scene "Game")
     │    └─ Presenter<GameView>
     └─ LoadState      (shown while a scene loads)
```

## Usage

### 1. Create a router

List every state of the game and the load state to use between scenes.
Register your services in `InitServices`.

```csharp
using System;
using maleric.MVP.Common;
using maleric.MVP.States;

public class Router : ARouter
{
    private LoadState _loadState;

    public override AState[] GetStates()
    {
        // Put the states that start a scene first.
        return new AState[] { new MainMenuState(), new GameState() };
    }

    public override ALoadState GetLoadState(Type targetStateType)
    {
        return _loadState ??= new LoadState();
    }

    protected override void InitServices()
    {
        base.InitServices();
        _serviceLocator.Register(new PlayerService());
    }
}
```

Put the router on a prefab and drop it into every scene you want to be able to
play from. If a scene is loaded that already has a router, the extra one
destroys itself. You can also spawn it with a `Kickstarter`.

### 2. Create states

A state belongs to a scene and owns its presenters.

```csharp
using maleric.MVP.Core.Presenter;
using maleric.MVP.Service;
using maleric.MVP.States;

public class GameState : AState
{
    public override string SceneName => "Game";

    private Presenter<GameView> _gamePresenter;

    public override void Setup(IServiceLocator services)
    {
        _gamePresenter = new Presenter<GameView>(this);
    }

    public override void Unsetup() => _gamePresenter = null;

    protected override void OnStateEnter()
    {
        _gamePresenter.Setup();
        _gamePresenter.SetVisible(true);
    }

    protected override void OnStateExit()
    {
        _gamePresenter.SetVisible(false);
        _gamePresenter.Unsetup();
    }
}
```

The load state shows progress while the next scene loads:

```csharp
using maleric.MVP.States;

public class LoadState : ALoadState
{
    protected override void OnStateEnter() { /* show loading screen */ }
    protected override void OnStateExit() { /* hide loading screen */ }
    protected override void OnProgressChanged(float progress) { /* update bar */ }
}
```

### 3. Create views and presenters

A view is a component in the scene. For a canvas UI, extend `UIView` and
assign the canvas, canvas group and raycaster in the inspector.

```csharp
using maleric.MVP.Core.View;

public class GameView : UIView { }
```

For simple screens `Presenter<TView>` is enough: it finds the view, parents it
under the state's object and handles visibility. For more logic, extend
`Presenter` and implement its setup, reference and visibility methods (see
`Samples/MVP/MainMenuPresenter.cs`).

To drive a view from data, give it a model:

```csharp
using System;
using maleric.MVP.Core.Model;
using maleric.MVP.Core.View;

public class ScoreModel : IModel
{
    public event Action OnModelChange;
    public int Score { get; private set; }

    public void Add(int points)
    {
        Score += points;
        OnModelChange?.Invoke();
    }

    public void Dispose() { }
}

public class ScoreView : UIView, IModelView<ScoreModel>
{
    public void OnModelChange(ScoreModel model)
    {
        // update the label with model.Score
    }
}
```

and link them with `Presenter<ScoreView, ScoreModel>`, overriding
`GetModelData()` to return the model.

### 4. Change state

From the router, or anything that has a reference to it:

```csharp
router.GoToState<GameState>();
```

If the target state uses another scene, the router enters the load state,
loads the scene asynchronously and then enters the target state.

## Samples

The `Samples` folder has a working example with two scenes (`Menu` and
`Game`), a `Router` prefab, a main menu state with its own presenter, view and
model, a game state that uses `Presenter<GameView>`, and a load state.
Add both scenes to the build settings, open `Menu` and press Play.

## License

No license has been chosen for this package yet.
