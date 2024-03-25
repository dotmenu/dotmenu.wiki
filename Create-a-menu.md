## Basics

To create a menu, you must first create an instance of the `Menu` class.

```csharp
Menu menu = Menu.New();
```

## Setting a prompt (optional)

The prompt is the message shown before the menu options.

```csharp
menu.SetPrompt("Select an option:");
```

## Set colors (optional)

You can change the foreground and background colors using the `Colors` method.

```csharp
menu.Colors(ConsoleColor.Yellow, ConsoleColor.Blue);
menu.ColorsWhenSelected(ConsoleColor.Blue, ConsoleColor.Yellow);
```

## Options

To add options, you can use the `AddOption` method. First, you specify the option name, then the action that'll be run.

```csharp
menu.AddOption(() => "Option 1", () => Console.WriteLine("You selected Option 1"));
menu.AddOption(() => "Option 2", () => Console.WriteLine("You selected Option 2"));
menu.AddOption(() => "Option 3", () => Console.WriteLine("You selected Option 3"));
```

## Dynamic Options (new)

Dynamic options are options that are updated every set amount of ms (default 1000).

You can change the ms using the TextUpdateDelay method.

```cs
menu.TextUpdateDelay(500);
```

Heres an example of a menu option that shows the current time:

```cs
menu.AddOption(() => $"Current Time: {DateTime.Now.ToString("HH:mm:ss")}", () => {});
```

## Assigning Shortcuts (optional)

You can assign keyboard shortcuts by adding the ConsoleKey you want to use at the end of the AddOption method.

```csharp
menu.AddOption("Option 1", () => EditOption(), ConsoleKey.A);
```

## Editing Options

You can edit the menu options using the `EditOptions` method.

```csharp
menu.EditOptions(options =>
{
    foreach (var option in options)
    {
        if (option.Text == "Option 2")
        {
            option.Text = "Option 4";
            break;
        }
    }
});
```

## Running the menu

To run the menu, you can use the `Run` method.

```csharp
menu.Run();
```
