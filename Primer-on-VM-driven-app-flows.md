# In this chapter...
1. [Another way of thinking](#another-way-of-thinking)
2. [So who's the boss?](#so-whos-the-boss)
3. [Agile in the Core](#agile-in-the-core)
4. [Down to the technical stuff](#down-to-the-technical-stuff)
5. [Your first MVPathway ViewModel](#your-first-mvpathway-viewmodel)
6. [ICommand you to do stuff](#icommand-you-to-do-stuff)
7. [Merely scratching the surface](#merely-scratching-the-surface)

### Another way of thinking

As you begin to learn about MVPathway, you will find out that the architecture for building apps on top of it is quite different than the traditional way. There are similarities, of course, but you will have to first familiarize yourself with the backbone architecture of an MVPathway-powered app in order to fully comprehend how they work. SOLID-oriented MVVM architectures are not everyone's cup of tea, and certainly not something you would be able to learn while drinking only one single such cup. While quite intuitive and self-explanatory, MVVM architectures have lots of new notions, uncommon to the traditional app developer, that you will have to carefully examine.

### So who's the boss?

Probably the most important rule for truly SOLID MVVM architectures is that **VMs drive the flow of the app** . As we've discussed in the "Introduction to MVVM" chapter, ViewModels are essentially a blueprint for the view. A VM describes the core BL-related properties of the view in an abstract, platform independent manner. In MVPathway. however, VMs have a much greater role. They are the very core building blocks of the app. They not only describe their views' properties, but also dictate the way the views interact and navigate from one another. Taken together, all the VMs describe a much bigger overall scheme for your app. In fact, just by looking at the ViewModels alone, a programmer should be able to fully understand the way your app behaves, not in a UI-oriented way, but rather in a UX-oriented one.

### Agile in the Core

Due to the nature of the way app flows are described exclusively through ViewModels in a platform-independent way, SOLID MVVM frameworks such as MVPathway are great choices for agile development teams, as the developers can write their code in a way much closer to the original business logic, keeping the source code more organized, and thus making refactoring easier when necessary. This way of working is great for projects with highly dynamic structures, where the overall architecture has not been fully planned from the beginning and is subject to change.

### Down to the technical stuff

A ViewModel is, at the end of the day, just a class. MVPathway has a base class for this, which is [BaseViewModel](https://github.com/UizzUW/MVPathway/blob/master/MVPathway/MVVM/BaseViewModel.cs).

BaseViewModel is an almost-empty class, containing two empty virtual methods - OnNavigatedTo and OnNavigatingFrom. These methods are called automatically by the **presenter**, a more advanced component about which we will be talking in future chapters. For now though, just know that these methods are called automatically when you're navigating to and from the VM, and that you can override them in your VMs to take necessary actions, such as loading initial data or garbage disposal.

The other interesting thing about BaseViewModel is that it inherits from [BaseObservableObject](https://github.com/UizzUW/MVPathway/blob/master/MVPathway/MVVM/BaseObservableObject.cs) - a class which does nothing more than implement [INotifyPropertyChanged](https://msdn.microsoft.com/en-us/library/system.componentmodel.inotifypropertychanged(v=vs.110).aspx). This is necessary in order for the bindings between the Views and VMs to work.

BaseObservableObject will also be your base class for your **ViewObjects**, another topic which we will be focusing on at a later time.

### Your first MVPathway ViewModel

For our first ViewModel, let's say we want to model a register form for a person. We'll call it RegisterViewModel and we will be needing the person's first name, last name and date of birth. Let's see how this would look :

```csharp
using System;
using MVPathway.MVVM;

public class RegisterViewModel : BaseViewModel
{
    #region Properties

    private string mFirstName;
    public string FirstName
    {
        get { return mFirstName; }
        set
        {
            mFirstName = value;
            OnPropertyChanged(nameof(FirstName));
        }
    }

    private string mLastName;
    public string LastName
    {
        get { return mLastName; }
        set
        {
            mLastName = value;
            OnPropertyChanged(nameof(LastName));
        }
    }

    private DateTime mDateOfBirth;
    public string DateOfBirth
    {
        get { return mDateOfBirth; }
        set
        {
            mDateOfBirth = value;
            OnPropertyChanged(nameof(DateOfBirth));
        }
    }

    #endregion
}
```

These are the very basics of defining a VM. Notice there are three properties in this one, properties that call OnPropertyChanged from their setters, so they can be bound to. I do not wish to call these "bindable properties" for reasons that will become clear later. A more appealing name for them would be **observable properties**. The way you bind to these is using the traditional Xamarin Forms binding API - please see [their documentation](https://developer.xamarin.com/guides/xamarin-forms/xaml/xaml-basics/data_binding_basics/) for that!

### ICommand you to do stuff!

So we've learned that we can expose properties on our VMs, but they are more or less actionless. How do we "make things move"? How do we describe the actual interaction, both with data and VM-to-VM? The answer is through commands.

Think of commands as events who don't suck so much. At their core they are object wrappers around methods, which indeed ultimately invoke these methods. They can also be parameterized if needed, so do not worry, none of the flexibility goes away - if anything, it gets bigger! One of the cool things you can do with commands is fire up async methods from within synchronous ones.

All commands must implement the ICommand interface - luckily, the guys over at Xamarin were kind enough to do it for us, hence the XF [Command](https://developer.xamarin.com/api/type/Xamarin.Forms.Command/) class came to be. It is a fairly simple to use class - you just have to pass a function to its constructor. Let's see an example. Say we wanted to have a command for registering the user into our app :

```csharp
public class RegisterViewModel : BaseViewModel
{
    #region Properties
    // other props

    private ICommand mRegisterCommand;
    public ICommand RegisterCommand
    {
        get
        {
            return mRegisterCommand ?? (mRegisterCommand = new Command(onRegister));
        }
    }

    #endregion
    ...
    #region Private methods

    private void onRegister()
    {
    }

    #endregion
}
```

And that is how we define a command. Note that they are read-only and have a lazy initialized singleton--like behaviour. The way we consume them is usually through bindings, but you can also call them manually from code when necessary by simply calling `MyCommand.Execute()`. Don't forget to also implement `onRegister`!

### Merely scratching the surface

This is just the beginning! In this chapter we have looked at how we define a basic ViewModel, by exposing properties and commands on it. We have yet to see how navigation actually looks like (hint - it probably has to do with commands) and there are still many mysteries to uncover. However you should now have the absolute basics of SOLID MVVM-driven architectures and should begin to understand how all this works. With that being said, onto the next chapter!