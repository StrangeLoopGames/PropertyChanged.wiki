When the option enabled in XML config:
```xml
<PropertyChanged DisableBeforeAfterForReadOnlyProperties="true" />
```
then instead of actual before/after values for read-only properties it will provide default values.
If you still need to receive real values then you can add `[ForceBeforeAfter]` for such property.

In most cases you only need to track values for settable properties and only aware when read only property changes so you can update description or tooltip. Often enough a before value and even an after value for such property may not be calculatable because of an incomplete object state and potentially the getter may throw NRE. So with that option you can avoid such errors and significantly improve performance in some cases if you need to track before/after values (i.e. with Interceptor).

Example:
```csharp
public class MyClass : INotifyPropertyChanged
{
    public string MyProperty { get; set; }
    [DependsOn("MyProperty")] public int MyPropertyLength => MyProperty.Length;

    public event PropertyChangedEventHandler PropertyChanged;

    public void OnPropertyChanged(string propertyName, object before, object after)
    {
        PropertyChanged?.Invoke(new PropertyChangedEventArgs(propertyName));
    } 
}
```

Without the option:
```csharp
public class MyClass : INotifyPropertyChanged
{
    string myProperty;
    public string MyProperty 
    { 
        get => myProperty;
        set => {
            var beforeMyProperty = MyProperty;
            var beforeMyPropertyLength = MyPropertyLength; // NRE for first assignment because current value of MyProperty is null
            myProperty = value;
            var afterMyProperty =  MyProperty;
            var afterMyPropertyLength = MyPropertyLength;
            OnPropertyChanged("MyPropertyLength", beforeMyPropertyLength, afterMyPropertyLength);
            OnPropertyChanged("MyProperty", beforeMyProperty, afterMyProperty);
        }
    }

    [DependsOn("MyProperty")] public int MyPropertyLength => MyProperty.Length;

    public event PropertyChangedEventHandler PropertyChanged;

    public void OnPropertyChanged(string propertyName, object before, object after)
    {
        PropertyChanged?.Invoke(new PropertyChangedEventArgs(propertyName));
    } 
}
```

With the option:
```csharp
public class MyClass : INotifyPropertyChanged
{
    string myProperty;
    public string MyProperty 
    { 
        get => myProperty;
        set => {
            var beforeMyProperty = MyProperty;
            myProperty = value;
            var afterMyProperty =  MyProperty;
            OnPropertyChanged("MyPropertyLength", null, null);
            OnPropertyChanged("MyProperty", beforeMyProperty, afterMyProperty);
        }
    }

    [DependsOn("MyProperty")] public int MyPropertyLength => MyProperty.Length;

    public event PropertyChangedEventHandler PropertyChanged;

    public void OnPropertyChanged(string propertyName, object before, object after)
    {
        PropertyChanged?.Invoke(new PropertyChangedEventArgs(propertyName));
    } 
}
```

If use `[ForceBeforeAfter]` like:
```csharp
[ForceBeforeAfter, DependsOn("MyProperty")] public int MyPropertyLength => MyProperty.Length;
```
then output will be same with and without the option.