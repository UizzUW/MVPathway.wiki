Before using MVPathway, you will need to have your solution setup in a specific way. You need your core PCL to target .NET Standard and your platform specific projects to use `project.json`-based configuration. I highly recommend going through [this article](https://xamarinhelp.com/dot-net-standard-pcl-xamarin-forms/) and following the same steps before going any further.

Once you have done that, you can `Install-Package MVPathway`into **all** your projects (PCL and platform specific). If you also wish to use MVPathway.Utils, you can also `Install-Package MVPathway.Utils` as well, but this one is only needed into the PCL though.

## Setting up Dependency Injection throughout your App

MVPathway is heavily reliant on DI. So much so that you can even register your **App** class into the dependency graph. In order to do this, we need to find a point into our app's execution before your App instance is being constructed. This means going into each platform project and asking MVPathway to create an App instance for you. The best place for that is the `LoadApplication(Application app)` method. This method is available on all platforms : on Android it is located into the `MainActivity.cs` during `OnCreate()`, on iOS inside `AppDelegate.cs` during `FinishedLaunching()`, and on UWP you can find it inside `MainPage.xaml.cs`, right in its constructor.

It generally looks something like this : 

```csharp
LoadApplication(new App());
```

In order to let MVPathway create it for us, we must change it to this :

```csharp
LoadApplication(PathwayCore.Create<App>());
```

This method is going to setup our core framework dependencies, register our app class into the DI container and return us a new instance which XF can use further.

**The best part about this is that we can use Dependency Injection into the App class constructor**

As MVPathway is fully modular (i.e. there is no "master" static class proxy that you can use to leverage the entire framework functionality, at least not since 2.0), we need to inject the proper services into our App.cs, which we will use in order to do further setup steps, such as registering our own services, VMs and pages, handling navigation, messaging etc.

You will generally want some of these five things injected into your App :

```csharp
public App(IDiContainer container,
           IViewModelManager vmManager,
           IPresenter presenter,
           IMessagingManager messagingManager,
           ILogger logger)
{}
```

These are the main components which you can use to interact with the framework. However, you can use any service you'd like, provided you had first registered it into DI before.