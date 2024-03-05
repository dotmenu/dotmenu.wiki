# Basics

To create a menu, you must first create an instance of the menu class.

```cs
Menu menu = new();
```

# Setting a prompt (optional)

The prompt is the message shown before the menu options.

```cs
menu.SetPrompt("Select an option:");
```

# Set colors (optional)

You can change the foreground and background colors using the `Colors` method.

**Note:** You must install Spectre.Console for this to work.

```cs
using Spectre.Console;
menu.Colors(Color.Yellow, Color.DarkBlue);
menu.ColorsWhenSelected(Color.DarkBlue, Color.Yellow);
```

# Options

To add options, you can use the `AddOption` method. First, you specify the option name, then the action that'll be run.

```cs
menu.AddOption("Option 1", () => Console.WriteLine("You selected Option 1"```;
menu.AddOption("Option 2", () => Console.WriteLine("You selected Option 2"```;
menu.AddOption("Option 3", () => Console.WriteLine("You selected Option 3"```;
```

# Assigning Shortcuts (optional)

You can assign keyboard shortcuts to options using the `Shortcut` method.

```cs
menu.Shortcut(ConsoleKey.D1, 0); // Shortcut for Option 1
menu.Shortcut(ConsoleKey.D2, 1); // Shortcut for Option 2
menu.Shortcut(ConsoleKey.D3, 2); // Shortcut for Option 3
```

# Editing Options

You can edit the menu options using the `EditOptions` method.

```cs
menu.EditOptions(options =>
{
    options.Add(new Option("New Option", () => Console.WriteLine("You selected the new option"```;
    options.Add(new Option("Edit Option", () => Console.WriteLine("You selected the edited option"```;
    options.RemoveAt(1);
}));
```

# Running the menu

To run the menu, you can use the `Run` method.

```cs
menu.Run();
```
