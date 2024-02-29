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