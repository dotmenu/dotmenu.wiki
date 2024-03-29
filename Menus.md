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

Y̶o̶u̶ ̶c̶a̶n̶ ̶e̶d̶i̶t̶ ̶t̶h̶e̶ ̶m̶e̶n̶u̶ ̶o̶p̶t̶i̶o̶n̶s̶ ̶u̶s̶i̶n̶g̶ ̶t̶h̶e̶ ̶`̶E̶d̶i̶t̶O̶p̶t̶i̶o̶n̶s̶`̶ ̶m̶e̶t̶h̶o̶d̶.̶  
This feature broke in recent updates and currently only allows getting text and removing options.
If you want to edit an options action for now you can only remove it and re-add it.
```csharp
menu.EditOptions(options =>
{
    string optionText = options[0].GetText();
    options.RemoveAt(0);
    menu.AddOption(() => optionText, () => Console.WriteLine("You selected Option 1"));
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
