Feature Service is an API that offers a standardized way to disable various Visual Studio features. 

Possible uses are:
* Inline rename to disable interactive popups
* Multi caret to disable completion 
* R# to disable completion in C# documents

Previously, extenders wishing to disable a Visual Studio features resorted to solutions that caused unwanted side effects and created a need from VS engineers to maintain these hacks.

Feature Service provides an extensible way to disable features or groups of features in specific scope or throughout the application.
* By disabling a group of features (e.g. popups), the extender does not need to revisit their code in the future when Visual Studio introduces a new feature, which is a popup.
* The scope is indicated by `IPropertyOwner`. This includes `ITextView`, which means that extender may disable a feature only in a specific editor.
* The API is defined in `Microsoft.VisualStudio.Utilities`

## FeatureDefinition

`FeatureDefinition` is a MEF part that registers a feature, later accessed by string. Applicable metadata:

* Required `Name(string)`, used to disable the feature or check its status
* Optional `BaseDefinition(string)`, which means that feature is disabled if its base feature is disabled

We provide a few feature names in `Microsoft.VisualStudio.Utilities.PredefinedEditorFeatureNames`:
`Editor`, `Popup`, `InteractivePopup` and `Completion`. This list will grow as we onboard more features.

## IFeatureServiceFactory

`IFeatureServiceFactory` is a MEF part used to obtain instances of `IFeatureService`

* `GlobalFeatureService` returns VS-wide `IFeatureService`
* `GetOrCreate(IPropertyOwner scope)` returns `IFeatureService` applicable to given scope, for example `ITextView`

## IFeatureController

`IFeatureController` is an empty interface used to uniquely identifies someone who attempts to disable a feature. 

* It prevents unintentional double-disables or double-enables.
* We use it also collect telemetry on who disables features we build 💔

## IFeatureService

`IFeatureService` is used to disable\restore a feature and to check its availability. 
* The service tracks disabled features in its scope (if obtained via `IFeatureServiceFactory.GetOrCreate(IPropertyOwner scope)`, unless this is a `IFeatureServiceFactory.GlobalFeatureService`
  * In implementation of each feature, we test if it is available in its closest scope, e.g. an `ITextView`. If it is available, we query the parent services, until the global feature service is reached. Only if feature is available in all scopes, VS answers that it is available.

* `IsEnabled(string featureName)` returns whether a feature or its base is disabled in this scope or parent scope.
  * This traverses the (small) hierarchy of scopes to produce an answer
* `Disable(string featureName, IFeatureController controller)` disables a feature
  * Returns a disposable `IFeatureDisableToken`. Disposing it cancels the request to disable.
* `EventHandler<FeatureUpdatedEventArgs> StateUpdated` notifies when a feature or its base was disabled or restored in this scope or parent scope. 
  * We don't recommend using it, though, as it is used for internal messaging and is raised even if the state of the feature ultimately has not changed (because of base features or other scopes overriding this scope's state)
* `GetCookie(string featureName)` offers quick access to the feature state

## IFeatureCookie

* `EventHandler<FeatureChangedEventArgs> StateChanged` notifies when the disabled state of the feature changed.
* `IsEnabled` offers O(1) access to the value
* `FeatureName` 

## Sample code:

Defining available features:
```
[Export]
[Name(nameof(MyFeature))]   // required
[BaseDefinition(PredefinedEditorFeatureNames.Popup)]   // zero or more BaseDefinitions are allowed
public FeatureDefinition MyFeature;
```

Disabling a feature:
```
[Import]
IFeatureServiceFactory FeatureServiceFactory;

IFeatureService globalService = FeatureServiceFactory.GlobalFeatureService;
IFeatureService localService = FeatureServiceFactory.GetOrCreate(scope); // scope is an IPropertyOwner

// Need to have a reference to <see cref="IFeatureController"/>:
IFeatureController MyFeatureController;

// Interact with the <see cref="IFeatureService"/>:
var token = globalService.Disable(PredefinedEditorFeatureNames.Popup, MyFeatureController);

// Dispose token to reenable the feature
token.Dispose();
```

Checking feature state:
```
[Import]
IFeatureServiceFactory FeatureServiceFactory;

IFeatureService globalService = FeatureServiceFactory.GlobalFeatureService;
IFeatureService localService = FeatureServiceFactory.GetOrCreate(scope); // scope is an IPropertyOwner

var cookie = localService.GetCookie(PredefinedEditorFeatureNames.Completion)

// Interact with the <see cref="IFeatureService"/>:
var test1 = localService.IsEnabled(PredefinedEditorFeatureNames.Completion); // returns false, because Popup is a base definition of Completion and because global scope is a superset of local scope.

var test2 = cookie.IsEnabled; // also returns false. This value is always up to date
```