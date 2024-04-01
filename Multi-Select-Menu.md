# Menu creation

To create a menu, you must first create an instance of the `MultiSelectMenu` class.

```csharp
Menu menu = MultiSelectMenu.New();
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

To add options, you can use the `AddOption` method. All you need to do is specify the option name.

```csharp
menu.AddOption(() => "Option";
```

# Getting checked optionz

To get the selected option you can use the GetCheckedOptions method

```cs
List<int> checkedOptions = menu.GetCheckedOptions();
```

# Action on enter

To set the action to run when enter is pressed you can use the ActionOnEnter method.
```cs
multiselect.ActionOnEnter(() =>
{
    Console.WriteLine("Selected(tab) options:");
    foreach (var index in multiselect._selectedOptions)
    {
        Console.WriteLine($"Option {index + 1}");
    }
});
```

# Hidden options

Hidden option are options that are not visible in the menu until unhidden.

```cs
menu.AddOption(...,hidden:true));
```

To unhide options see [Editing options](#editing-options)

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

```cs
menu.AddOption(() => $"Current Time: {DateTime.Now.ToString("HH:mm:ss")}",...);
```

# Assigning Shortcuts

You can assign keyboard shortcuts by adding the ConsoleKey you want to use at the end of the AddOption method.

```csharp
menu.AddOption(..., ConsoleKey.A);
```

# Editing Options

To edit options you can use `menu.options[index].Action()'
Replace "menu" with the name of your menu, index with the options index and action with either SetText or SetHidden.

# Running the menu

To run the menu, you can use the `Run` method.

```csharp
while(true)
{
   menu.Run(); 
}
```
