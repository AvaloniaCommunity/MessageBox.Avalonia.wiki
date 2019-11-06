<h1>API:</h1>

<h2>DTO:</h2>
(Data Transfer Object)

<h3>MessageBoxParams:</h3>

```cs
 public class MessageBoxParams
    {
        public bool ShowInCenter { get; set; } = true;
        public bool CanResize { get; set; } = false;
        public string ContentTitle { get;  set; } = string.Empty;
        public string ContentHeader { get;  set; } = null;
        public string ContentMessage { get;  set; } =string.Empty;
        public int? MaxWidth { get; set; } = null;
        public ButtonEnum Button { get; set; } = ButtonEnum.Ok;
        public Icon Icon { get; set; } = Icon.Avalonia;
        public Bitmap WindowIcon { get; set; } = null;
        public Style Style { get; set; } = Style.None;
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


<h2>Public methods:</h2>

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
  public Task<MessageBoxResult> ShowDialog(Window ownerWindow)

```
<h4>Returns:</h4>
One of the <b>Task<string></b> with button's name if window closed with [x] - return null.


<h3>CreateCustomWindow:</h3>
Allow to create message box with custom buttons

```cs
  public static MessageBoxWindow CreateCustomWindow(MessageBoxCustomParams dto)

```
<h4>Returns:</h4>
Return instance of MessageBoxWindow

<h2>Constructors:</h2>

```cs
  public MessageBoxWindow(string title, string message)

```
Create instance with ok button, title and message

```cs
  public MessageBoxWindow(MessageBoxParams @params)

```
Create instance which you can customize with MessageBoxParams Dto