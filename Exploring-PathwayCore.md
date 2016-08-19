# In this chapter...
1. [Diving into the framework's Core](#diving-into-the-frameworks-core)
2. [Anatomy of App.cs](#anatomy-of-appcs)
3. [Services and service contracts](#services-and-service-contracts)
4. [Dependency Injection](#dependency-injection)
5. [Registering services](#registering-services)
6. [Registering ViewModels for Pages](#registering-viewmodels-for-pages)
7. [Merely scratching the surface](#merely-scratching-the-surface)


### Diving into the framework's Core

PathwayCore is the main way you interact with MVPathway. At its core (pun intended) it's just a static class whose main purpose is to expose the framework's functionality to you, the developer, in a well organized way. Before we take a look at what this functionality actually is, I recommend you sideload [its source code](https://github.com/UizzUW/MVPathway/blob/master/MVPathway/PathwayCore.cs) into another tab, for reference.

### Anatomy of App.cs

The starting point of your app is, of course, App.cs. This crucial class describes your starting point for your app, as well as exposes its main lifecycle events. When using MVPathway, we will also use it to setup the framework. There are 3 main things we must do :

* Register our services
* Register our VMs to their Pages
* Registering a presenter

I like translating these into 3 respective methods, for code cleanness' sake. All 3 will be called from the constructor. So, ultimately, your App.cs should look like this:

```csharp
public class App
{
    public App()
    {
        registerServices();
        registerViewModelsForPages();
        registerPresenter();
    }
    
    private void registerServices()
    {
    }

    private void registerViewModelsForPages()
    {
    }

    private void registerPresenter()
    {
    }

    // lifecycle methods etc
}
```

Of course, these methods are no magic trick - we will have to write some code in them. Let's take them one by one and see hoow they may be of help to us.

### Services and service contracts

Services play a vital role in MVPathway architectures - they solve a certain domain model problem. Or in other words, are components that specialize in solving an isolated problem (or range of problems) for a particular subset of your business logic. For example, you could have an AccountService that manages your login credentials, a SettingsService for caching user preferences, a DataService for getting your business entities from the server etc.

Services are always programmed against a **contract** (interface) that you first write, contract which should describe what that service can do for you. Let's take the AccountService for example. I would first define the following contract :

```csharp
public interface IAccountService
{
    string CurrentUser { get; }
    Task<bool> Login(string username, string password);
    Task<bool> Logout();
}
```

My IAccountService describes a service that can login / logout to a server, as well as provide the currently logged in user. I can then, after implementing this contract into an actual concrete class, consume it from another service, thus making it a **dependency** of that service.

Let's implement this contract into a (quite stupid) SimpleAccountService :

```csharp
public class SimpleAccountService : IAccountService
{
    private const string cUser = "root";
    private const string cPass = "toor";

    public string CurrentUser { get; private set; }

    public async Task<bool> Login(string username, string password)
    {
        if(username == cUser && password == cPass)
        {
            CurrentUser = username;
            return true;
        }
        return false;
    }

    public async Task<bool> Logout()
    {
        CurrentUser = null;
        return true;
    }
}
```

This SimpleAccountService of ours doesn't do much - just checks the user's input against some hardcoded credentials. I have made the two methods return Task<bool> to emphasize the fact that you would usually want check the credentials against a server, process which is usually done through an async HTTP client API.

Now that I have my IAccountService implemented, I can consume it. Let's say we want to display a greeting to the user. For that, we will need a VM associated to that page, and that VM will have to get the current user's username, thus becoming **dependent** on IAccountService. We could just create a new instance of SimpleAccountService on our VM, but we can do far better than that.

### Dependency Injection

Dependency Injection is a design pattern, an implementation of the Inversion of Control architectural phillosophy. What DI allows us to do is **automatically inject dependencies into their dependants**. Instead of manually creating an instance of an implementation of IAccountService (i.e. new-ing up a SimpleAccountService instance), we can just specify **we depend on** an IAccountService implementation and just let MVPathway automatically provide one for us. MVPathway can do this with the use of what is called a **DI container** inside which both the dependency and the dependant have to be registered.

MVPathway comes with an integrated DI container. All you have to do is just register your stuff into it.

Let's see how all that we've talked about up until now looks like in actual code :

```csharp
public class GreetingViewModel : BaseViewModel
{
    private readonly IAccountService mAccountService;

    public string Greeting => $"Hello, {mAccountService.CurrentUsername}";

    public GreetingViewModel(IAccountService accountService)
    {
        mAccountService = accountService;
    }
}
```

Let's think about what we are doing here for a bit. We are injecting an instance of an implementation of IAccountService into our VM by using a parameter in its constructor. **That is how DI is always done, through constructor injection.** We are also caching it for later use into our mAccountService member. Finally, we are building the greeting as a property by using information provided by our IAccountService instance, property to which we will probably bind from a Page.

So far so good, but this will not work yet. We will first have to register our IAccountService into MVPathway's DI container. MVPathway can't just know what implementation of it to inject into our VM - we only have one, SimpleAccountService, but you could have multiple! That's why you have to specify which one to use throughout your app's dependency graph. Here's where PathwayCore comes in.

### Registering services

Coming back to our ```registerServices();``` method, here is where we will register ALL our services into MVPathway's DI container. You don't have to register them here - you can do it **at any time during runtime** - however, if you will try to inject a service that is not yet registered, you will get an exception and your app will crash, so bear that in mind. For now, though, we will keep it simple and register our IAccountService here :

```csharp
private void registerServices()
{
    PathwayCore.RegisterInterface<IAccountService,AccountService>();
}
```

Boom! It's that simple! Your service is now registered into the DI container. However, our app will still not work. Remember, I've said earlier that **both the dependency and the dependant must be registered** - we have only registered the dependency for now (IAccountService), so what about GreetingsViewModel? It implements no interface, so how can we possibly register it?

### Registering ViewModels for Pages

So far, we have been living into this fantasy world where we could just say we can bind a Page's (or one of its childrens') property to a VM's property. But for that to happen, there has to be a link between the Page and ViewModel. Each Page can have one VM associated to it, acting as its **Binding Contexxt**. A Page's binding context is the object acting as the Page bindings' source.

Once again, MVPathway jumps to our rescue :

```csharp
private void registerViewModelsForPages()
{
    PathwayCore.RegisterPage<GreetingsViewModel,GreetingsPage>();
}
```

Now the link between the Page and VM has been created and all bindings will automagically work. But there's one more bonus : **This method also registers the VM inside MVPathway's DI container!** So the moral here is : if you want to add your VMs to your dependency graph, you will have to register them for an associated page.

-- TO BE CONTINUED