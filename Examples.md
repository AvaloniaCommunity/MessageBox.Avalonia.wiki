The easiest way to get started is this:

![](https://github.com/AvaloniaCommunity/MessageBox.Avalonia/blob/master/Images/stadard.png)

```cs 
var messageBoxStandardWindow = MessageBox.Avalonia.MessageBoxManager
  .GetMessageBoxStandardWindow("title", "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed...");
messageBoxStandardWindow.Show();
```
---

Add window icon, by using string file path or bitmap:

![](https://github.com/AvaloniaCommunity/MessageBox.Avalonia/blob/master/Images/window-icon.png)

```cs
 var messageBoxStandardWindow = MessageBox.Avalonia.MessageBoxManager.GetMessageBoxStandardWindow(
                new MessageBoxStandardParams
                {
                    ButtonDefinitions = MessageBoxAvaloniaEnums.ButtonEnum.YesNoCancel,
                    ContentTitle = "title",
                    ContentHeader = "header",
                    ContentMessage = "Message",
                    WindowIcon = new WindowIcon("icon-rider.png")
                });
```

---

Or this, with default buttons from the default `ButtonEnum`:

![](https://github.com/AvaloniaCommunity/MessageBox.Avalonia/blob/master/Images/Base2.png)

```cs
var msBoxStandardWindow = MessageBox.Avalonia.MessageBoxManager
    .GetMessageBoxStandardWindow(new MessageBoxStandardParams{
        ButtonDefinitions = ButtonEnum.OkAbort,
        ContentTitle = "Title",
        ContentMessage = "Message",
        Icon = Icon.Plus,
        Style = Style.UbuntuLinux
    });
msBoxStandardWindow.Show();
```

---

Or like this, with custom buttons:

![](https://github.com/AvaloniaCommunity/MessageBox.Avalonia/blob/master/Images/custom.png)

```cs
 var messageBoxCustomWindow = MessageBox.Avalonia.MessageBoxManager
                .GetMessageBoxCustomWindow(new MessageBoxCustomParams
                {
                    Style = Style.UbuntuLinux,
                    ContentMessage = "支持FontFamily",
                    FontFamily = "Microsoft YaHei,Simsun",
                    ButtonDefinitions = new[] {
                        new ButtonDefinition {Name = "My"},
                        new ButtonDefinition {Name = "Buttons", Type = ButtonType.Colored}
                    },
                    WindowStartupLocation = WindowStartupLocation.CenterOwner
                });
messageBoxCustomWindow.Show();
```

---

Or like this, with Markdown text:

![](https://github.com/AvaloniaCommunity/MessageBox.Avalonia/blob/master/Images/markdown.png)

```cs
var messageBoxMarkdownWindow = MessageBox.Avalonia.MessageBoxManager
    .GetMessageBoxCustomWindow(new MessageBoxCustomParams()
    {
        Icon = MessageBoxAvaloniaEnums.Icon.Info,
        ContentHeader = "Update is available! (not really)",
        ContentMessage = "## 🚀 Features\r\n\r\n" +
                            "- A cool feature\r\n\r\n" +
                            "## 📦 Dependencies\r\n\r\n" +
                            "- Bump antigravity from 1 to 2 @dependabot[bot]\r\n" +
                            "- Bump magic from 2 to 3 by @dependabot[bot]",
        Markdown = true,
        ButtonDefinitions = new[]
            {
                new ButtonDefinition { Name = "Update now", IsDefault = true },
                new ButtonDefinition { Name = "Maybe later", IsCancel = true }

            },
    });
messageBoxMarkdownWindow.Show();
```

---

And you may use your own images:

![](https://github.com/AvaloniaCommunity/MessageBox.Avalonia/blob/master/Images/customImage.png)

```cs
 var messageBoxCustomWindow = MessageBox.Avalonia.MessageBoxManager
                .GetMessageBoxCustomWindow(new MessageBoxCustomParamsWithImage
                {
                    Style = Style.UbuntuLinux,
                    ContentMessage = "Message",
                    Icon = new Bitmap("./icon-rider.png"),
                    ButtonDefinitions = new[] {
                        new ButtonDefinition {Name = "My"},
                        new ButtonDefinition {Name = "Buttons", Type = ButtonType.Colored}
                    },
                    WindowStartupLocation = WindowStartupLocation.CenterOwner
                });
 messageBoxCustomWindow.Show();
```
---

Also you may use hyperlink boxes:

![](https://github.com/AvaloniaCommunity/MessageBox.Avalonia/blob/master/Images/link.png)


```cs
 var messageBoxCustomWindow = MessageBox.Avalonia.MessageBoxManager.GetMessageBoxHyperlinkWindow(new MessageBoxHyperlinkParams()
            {
                CanResize = true,
                Style = MessageBoxAvaloniaEnums.Style.MacOs,
                HyperlinkContentProvider = new[]{
                    new HyperlinkContent { Alias = "dedede         ", Url = "https://avaloniaui.net/docs/styles/styles" },
                    new HyperlinkContent { Alias="edvyydebbvydebvyed         "},
                    new HyperlinkContent { Url= "https://avaloniaui.net/docs/styles/styles" }
                },
                WindowStartupLocation = WindowStartupLocation.CenterScreen,
                ButtonDefinitions = MessageBoxAvaloniaEnums.ButtonEnum.Ok
            });
messageBoxCustomWindow.Show();
```

---