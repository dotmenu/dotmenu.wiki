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

You can change the foreground and background colors using the `Colors` method.

```csharp
menu.Color(OptionColor.Yellow, OptionColor.Blue);
menu.ColorsWhenSelected(OptionColor.Blue, OptionColor.Yellow);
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
To unhide options see [[Editing options|#Editing options]]

```cs
menu.AddOption(() => "Option 3", () => Console.WriteLine("You selected Option 3", hidden:true));
```

# Prefix

The prefix is the text shown before the name of the option.
```cs
menu.SetOptionPrefix("Option: ")
```

# Selector

The selector is the text shown before the name of the option when it is selected.

```cs
menu.SetOptionSelector(">");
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

You can edit the menu options using the `EditOptions` method 

```csharp
menu.EditOptions(options =>
{
    options[1].SetHidden(false);
    options[2].SetText("Hello world!);
    options[3] = new Option(() => $"Current Time: {DateTime.Now.ToString("HH:mm:ss")}", () => {});
    options.RemoveAt(0);
});
```
For editing option text you must just remove the option and re-add it with the same action and different name.
This will be fixed in 1.3.

# Running the menu

To run the menu, you can use the `Run` method.

```csharp
while(true)
{
   menu.Run(); 
}
```
