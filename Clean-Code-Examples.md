# 🧼 Clean Code Examples

## ✅ Good
```csharp
var orders = orderService.GetPendingOrders();
foreach (var order in orders)
{
    Process(order);
}
```

## ❌ Bad
```csharp
var a = service.Get(); for(int i=0;i<a.Length;i++){Do(a[i]);}
```

Use descriptive names, readable formatting, and proper structure.