When the option enabled in XML config:
```xml
<PropertyChanged AddPropertyChangedInvoker="true" />
```
then all `INotifyPropertyChanged` types with non-custom `PropertyChanged` event will implement `INotifyPropertyChangedInvoker` interface. With the interface you can invoke `PropertyChanged` event via `InvokePropertyChanged` interface method.

**When the option used ensure Package dependency doesn't have `PrivateAssets=true` attribute which required by default because without the option `PropertyChanged` dependency cleared**

Source
```c#
public ABC : INotifyPropertyChanged
{
    public event PropertyChanged;   
}
```

Generated

```csharp
public class ABC : INotifyPropertyChanged, INotifyPropertyChangedInvoker
{
    public event PropertyChanged;   
	
    [GeneratedCode] public void InvokePropertyChanged(PropertyChangedEventArgs args) => PropertyChanged?.Invoke(this, args);
}
```

## Interceptors

When `AddPropertyChangedInvoker` enabled then you can use `Intercept` method with `INotifyPropertyChangedInvoker` instead of `Action` callback.

```csharp
public static class PropertyChangedNotificationInterceptor
{
    public static void Intercept(INotifyPropertyChangedInvoker invoker, string propertyName) => invoker.InvokePropertyChanged(new PropertyChangedEventArgs(propertyName));
}
```

or 

```csharp
public static class PropertyChangedNotificationInterceptor
{
    public static void Intercept(INotifyPropertyChangedInvoker invoker, string propertyName, object before, object after) => invoker.InvokePropertyChanged(new PropertyChangedEventArgs(propertyName));
}
```