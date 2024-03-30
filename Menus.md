# Adding directive

For the package to work you must add the Natesworks.DotMenu directive.

```cs
using Natesworks.DotMenu;
```

# Menu creation

To create a menu, you must first create an instance of the `Menu` class.

```csharp
Menu menu = Menu.New();
```

# Prompt

The prompt is the message shown before the menu options.

```csharp
menu.SetPrompt("Select an option:");
```

# Colors

You can change the foreground and background colors using the `Colors` method

```csharp
menu.Color(OptionColor.Yellow, OptionColor.Blue);
menu.ColorsWhenSelected(OptionColor.Blue, OptionColor.Yellow);
```

...or you can change it for one specific option by adding

```cs
menu.AddOption(...,fg:OptionColor.White,bg:OptionColor.Black,selectedFg:OptionColor.Black,selectedBg:OptionColor.White);
```

# Options

To add options, you can use the `AddOption` method. First, you specify the option name, then the action that'll be run.

```csharp
menu.AddOption(() => "Option 1", () => Console.WriteLine("You selected Option 1"));
menu.AddOption(() => "Option 2", () => Console.WriteLine("You selected Option 2"));
menu.AddOption(() => "Option 3", () => Console.WriteLine("You selected Option 3"));
```

# Hidden options

If you want to add a hidden option you can add hidden:true.
To unhide options see [Editing options](#editing-options)

```cs
menu.AddOption(...,hidden:true));
```

# Prefix

The prefix is the text shown before the name of the option

```cs
menu.SetOptionPrefix("Option: ");
```

...or you can change it for one specific option by adding

```cs"
menu.AddOption(...,prefix:"Option: ");
```

# Selector

The selector is the text shown before the name of the option when it is selected.

```cs
menu.SetOptionSelector(">");
```

...or you can change it for one specific option by adding

```cs"
menu.AddOption(...,selector:">");
```

# Dynamic Options

Dynamic options are options that automatically update, when their value changes.

Here's an example of a menu option that shows the current time:

```cs
menu.AddOption(() => $"Current Time: {DateTime.Now.ToString("HH:mm:ss")}", () => {});
```

# Assigning Shortcuts (optional)

You can assign keyboard shortcuts by adding the ConsoleKey you want to use at the end of the AddOption method.

```csharp
menu.AddOption("Option 1", () => EditOption(), ConsoleKey.A);
```

# Editing Options

To edit options you can use `menu.options[index].Action()'
Replace "menu" with the name of your menu, index with the options index and action with either SetText, SetAction, SetHidden.

# Running the menu

To run the menu, you can use the `Run` method.

```csharp
while(true)
{
   menu.Run(); 
}
```
