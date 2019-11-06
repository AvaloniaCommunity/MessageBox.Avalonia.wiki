<h1>API:</h1>

<h2>DTO:</h2>
(Data Transfer Object)

<h3>MessageBoxParams:</h3>

```cs
 public class MessageBoxStandardParams
    {
        public bool CanResize { get; set; } = false;
        public bool ShowInCenter { get; set; } = true;
        public string ContentTitle { get;  set; } = string.Empty;
        public string ContentHeader { get;  set; } = null;
        public string ContentMessage { get;  set; } =string.Empty;
        public int? MaxWidth { get; set; } = null;
        public ButtonEnum ButtonDefinitions { get; set; } = ButtonEnum.Ok;
        public Icon Icon { get; set; } = Icon.Avalonia;
        public Bitmap WindowIcon { get; set; } = null;
        public Style Style { get; set; } = Style.None;
        public MsBoxStandardWindow Window { get; set; }
    }

 public class MessageBoxCustomParams
    {
        public bool CanResize { get; set; } = false;
        public bool ShowInCenter { get; set; } = true;
        public string ContentTitle { get;  set; } = string.Empty;
        public string ContentHeader { get;  set; } = null;
        public string ContentMessage { get;  set; } =string.Empty;
        public int? MaxWidth { get; set; } = null;
        public IEnumerable<ButtonDefinition> ButtonDefinitions { get; set; } 
        public Icon Icon { get; set; } = Icon.Avalonia;
        public Bitmap WindowIcon { get; set; } = null;
        public Style Style { get; set; } = Style.None;
        public MsBoxCustomWindow Window { get; set; }
    }

```

<h2>Enums:</h2>

<h3>Button:</h3>

```cs
 public enum ButtonEnum
    {
       
        Ok,
       
        YesNo,
        
        OkCancel,
       
        OkAbort,
       
        YesNoCancel,
       
        YesNoAbort
       
    }

public enum ButtonType
    {
        Default,
        Colored
    }

public enum ButtonResult
    {
        Ok,
        Yes,
        No,
        Abort,
        Cancel,
        None
    }
```
<h3>Icon:</h3>

```cs
 public enum Icon
    {
        None,
        Success,
        Error,
        Info,
        Warning,
        Avalonia,
        Battery,
        Bluetooth,
        Database,
        Forbidden,
        Lock,
        Plus,
        Setting,
        Speaker,
        Stop,
        Stopwatch,
        Wifi
    }

```
<h3>Style:</h3>

```cs
 public enum Style
    {
        None,
        Windows,
        MacOs,
        UbuntuLinux,
        MintLinux,
        DarkMode
    }
```


<h2>Ms classes:</h2>

<h3>MsBoxCustomWindow:</h3>

<h3>Show:</h3>
Displays a message box 

```cs
 public Task<string> Show()
```
<h4>Returns:</h4>
One of the <b>Task<string></b> with button's name if window closed with [x] - return null.

<h3>ShowDialog:</h3>

Displays a message box as dialog window .

```cs
  public Task<string> ShowDialog(Window ownerWindow)

```
<h4>Returns:</h4>
One of the <b>Task<string></b> with button's name if window closed with [x] - return null.

<h3>MsBoxStandardWindow:</h3>

Displays a message box 

<h3>Show:</h3>
Displays a message box 

```cs
 public Task<string> Show()
```
<h4>Returns:</h4>
One of the <b>Task<ButtonResult></b> with button's name if window closed with [x] - return ButtonResult.None.

<h3>ShowDialog:</h3>

Displays a message box as dialog window .

```cs
  public Task<ButtonResult> ShowDialog(Window ownerWindow)

```
<h4>Returns:</h4>
One of the <b>Task<ButtonResult></b> with button's name if window closed with [x] - return ButtonResult.None.

<h2>Manager:</h2>

<h3>MessageBoxManager:</h3>

<h3>GetMessageBoxCustomWindow:</h3>

create custom messagebox class

<h4>Params:</h4>

MessageBoxCustomParams

<h4>Returns:</h4>
MsBoxCustomWindow

<h4>Example:</h4>

```cs
            var messageBoxCustomWindow = MessageBox.Avalonia.MessageBoxManager.GetMessageBoxCustomWindow(new MessageBoxCustomParams {
                Style = Style.UbuntuLinux,
                ContentMessage = "Message",
                ButtonDefinitions = new []{new ButtonDefinition{Name = "My"},new ButtonDefinition{Name = "Buttons",Type = ButtonType.Colored} }
            });
            messageBoxCustomWindow.Show();
```

<h3>MessageBoxManager:</h3>

<h3>GetMessageBoxStandardWindow:</h3>

create standart messagebox class

<h4>Params:</h4>

MessageBoxStandardParams

<h4>Returns:</h4>
MsBoxStandardWindow

<h4>Example:</h4>

```cs
            var msBoxStandardWindow = MessageBox.Avalonia.MessageBoxManager.GetMessageBoxStandardWindow(new MessageBoxStandardParams{
                ButtonDefinitions = ButtonEnum.OkAbort,
                ContentTitle = "Title",
                ContentMessage = "Message",
                Icon = Icon.Plus,
                Style = Style.UbuntuLinux
            });
            msBoxStandardWindow.Show();
```

<h3>GetMessageBoxStandardWindow:</h3>

create standart messagebox class

<h4>Params:</h4>

`string title, string text,ButtonEnum @enum = ButtonEnum.Ok, Icon icon = Icon.Avalonia, Style style = Style.None`

<h4>Returns:</h4>
MsBoxStandardWindow

<h4>Example:</h4>

```cs
 
var messageBoxStandardWindow = MessageBox.Avalonia.MessageBoxManager.GetMessageBoxStandardWindow("title","orem ipsum dolor sit amet, consectetur adipiscing elit, sed...");
messageBoxStandardWindow.Show();
```




