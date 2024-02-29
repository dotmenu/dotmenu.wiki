# Basics

To create a menu you must first create an instance of the menu class.

```cs
Menu menu = new();
```

# Setting a prompt (optional)

The prompt is the messages sent before the menu options.

```cs
menu.Prompt("Select an option:");
```

# Set colours (optional)

You can change the foreground and background with the colors method.

```cs
menu.Colors(ConsoleColor.Yellow, ConsoleColor.DarkBlue)  
```
```cs
menu.ColorsWhenSelected(ConsoleColor.DarkBlue, ConsoleColor.Yellow);
```

# Options

To add options you can use the AddOption method. First you specify the option name then the action that'll be run and finally the prompt.

```cs
menu.AddOption("Option 1", () => Console.WriteLine("You selected Option 1"), "> ", " <")
    .AddOption("Option 2", () => Console.WriteLine("You selected Option 2"), "[ ", " ]")
    .AddOption("Option 3", () => Console.WriteLine("You selected Option 3"), "- ", " -");
```

# Running the menu

To run the menu you can use the Run method.

```cs
menu.Run();
```