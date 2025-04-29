# 🧱 SOLID Principles

The SOLID principles are five key design rules for building maintainable software.

## 🔠 Overview

- **S** – Single Responsibility
- **O** – Open/Closed
- **L** – Liskov Substitution
- **I** – Interface Segregation
- **D** – Dependency Inversion

## 🧪 Example: Single Responsibility
```csharp
public class ReportGenerator
{
    public void GenerateReport() { /* Logic */ }
}

public class ReportPrinter
{
    public void PrintReport() { /* Logic */ }
}
```
Each class has one reason to change.