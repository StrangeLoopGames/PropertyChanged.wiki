In case if you require more control when property notifications emitted you can use `OnlyNotifyWithAttributes` config option.

Configuration example:

```xml
<PropertyChanged OnlyNotifyWithAttributes="System.ComponentModel.DisplayNameAttribute,System.ComponentModel.DescriptionAttribute"/>
```

In case if the option is set then only properties with at least one of attributes from the list will be notified for changes. Though these properties still notifies dependent properties (i.e. when [DependsOn] or [AlsoNotifyFor] attributes used) and invokes `On_PropertyName_Changed` methods (either implicit or specified with [OnChangedMethod] attribute).

Example:

```c#
public class ClassWithAttributedProperties : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler? PropertyChanged;

    public List<string> Notifications = new List<string>();

    [DisplayName] public string? DisplayName { get; set; }
    [Description] public string? Description { get; set; }
    [AlsoNotifyFor(nameof(DisplayName))] public string? NoOwnNotify { get; set; }

    public ClassWithAttributedProperties() => PropertyChanged += (_, args) => Notifications.Add($"event:{args.PropertyName}");

    public void OnNoOwnNotifyChanged() => Notifications.Add("method:NoOwnNotify");
}
```

and usage code (entries added to Notification after each setter call described in comments)

```c#
var obj = new ClassWithAttributedProperties();
obj.Name = "My Name";                   // "event:DisplayName"
obj.Description = "My Description";     // "event:Description"
obj.NoOwnNotify = "Value";              // "event:DisplayName" "method:NoOwnNotify"
```
