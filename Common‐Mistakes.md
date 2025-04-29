# ❌ Common Mistakes in C#

## 🔁 Mistake: Catching all exceptions
```csharp
try { /* ... */ }
catch (Exception ex) { Console.WriteLine("Error"); }
```
✅ Prefer specific exceptions.

## 🔁 Mistake: Using magic numbers
```csharp
if (score > 90) { /* ... */ }
```
✅ Replace with named constants.