Before using MVPathway, you will need to have your solution setup in a specific way. You need your core PCL to target .NET Standard and your platform specific projects to use `project.json`-based configuration. I highly recommend going through [this article](https://xamarinhelp.com/dot-net-standard-pcl-xamarin-forms/) and following the same steps before going any further.

Once you have done that, you can `Install-Package MVPathway`into **all** your projects (PCL and platform specific). If you also wish to use MVPathway.Utils, you can also `Install-Package MVPathway.Utils` as well, but this one is only needed into the PCL though.

## Setting up Dependency Injection throughout your App

MVPathway is heavily reliant on DI. So much so that you can even register your **App** class into the dependency graph. In order to do this, we need to find a point into our app's execution before your App instance is being constructed. This means going into each platform project and asking MVPathway to create an App instance for you. The best place for that is the `LoadApplication(Application app)` method. This method is available on all platforms :

* on Android it is located into the `MainActivity.cs` during `OnCreate()`
* on iOS it is inside `AppDelegate.cs` during `FinishedLaunching()`
* on UWP you can find it inside `MainPage.xaml.cs`, right in its constructor.

It generally looks something like this : 

```csharp
LoadApplication(new App());
```

In order to let MVPathway create it for us, we must change it to this :

```csharp
LoadApplication(PathwayCore.Create<App>());
```

This method is going to setup our core framework dependencies, register our app class into the DI container and return us a new instance which XF can use further.

As MVPathway is fully modular (i.e. there is no "master" static class proxy that you can use to leverage the entire framework functionality, at least not since 2.0), we need to inject the proper services into our App.cs, which we will use in order to do further setup steps, such as registering our own services, VMs and pages, handling navigation, messaging etc. Unfortunately, using DI is not possible. This is because you need some place to override the built-in MVPathway components, before the App.cs is being constructed. This would require some kind of separate class that should be able to be called from within the Core project, so that you don't have to write the same overrides on each platform. This is an area which is still under discussion / development. However, the way this currently works is by implementing 3 new lifecycle methods into the App class : `Configure`, `Init` and `Run`. Your App class will also have to inherit from `PathwayApplication` instead of XF's standard `Application` class.

```csharp
namespace MyApp.Core
{
  public partial class App : PathwayApplication
  {
    public override void Configure(IPathwayBuilder builder)
    {
      base.Configure(builder);
      // override MVPathway components here
    }

    public override void Init(IDiContainer container,
                              IViewModelManager vmManager,
                              IMessagingManager messagingManager,
                              IPresenter presenter,
                              ILogger logger)
    {
      base.Init(container, vmManager, messagingManager, presenter, logger)ș
      // register your services, pages, VMs etc here
    }

    public override async Task Run()
    {
      // describe your app start here (i.e. show your first VM etc)
    }

    // other lifecycle methods and stuff
  }
}
```

Note the `partial` keyword. If you are also using `App.xaml.cs`, you also have to change the base class of your App in there too :

```xml
<?xml version="1.0" encoding="utf-8" ?>
<mvp:PathwayApplication xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="MyApp.Core.App"
             xmlns:mvp="clr-namespace:MVPathway;assembly=MVPathway">
  <!-- resources and other declarations here -->
</mvp:PathwayApplication>
```