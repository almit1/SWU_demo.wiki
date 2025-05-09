
# SOLID Principles in C#

The SOLID principles are a set of five design principles intended to make software designs more understandable, flexible, and maintainable.

---

## 🔹 S — Single Responsibility Principle (SRP)

**A class should have only one reason to change.**

### ✅ Good Example:
```csharp
public class InvoicePrinter {
    public void Print(Invoice invoice) {
        // Logic for printing invoice
    }
}

public class InvoiceSaver {
    public void Save(Invoice invoice) {
        // Logic for saving invoice
    }
}
```

> Each class handles only one responsibility: printing or saving.

---

## 🔹 O — Open/Closed Principle (OCP)

**Software entities should be open for extension, but closed for modification.**

### ✅ Good Example:
```csharp
public abstract class Discount {
    public abstract decimal Calculate(decimal total);
}

public class NoDiscount : Discount {
    public override decimal Calculate(decimal total) => total;
}

public class SeasonalDiscount : Discount {
    public override decimal Calculate(decimal total) => total * 0.9m;
}
```

> Add new discount types without changing existing logic.

---

## 🔹 L — Liskov Substitution Principle (LSP)

**Derived classes must be substitutable for their base classes.**

### ✅ Good Example:
```csharp
public abstract class Bird {
    public abstract void Fly();
}

public class Sparrow : Bird {
    public override void Fly() {
        // Implementation
    }
}
```

> `Sparrow` can replace `Bird` without breaking the program.

🛑 **Bad Example:** A `Penguin` that can't fly violates LSP if added here.

---

## 🔹 I — Interface Segregation Principle (ISP)

**Clients should not be forced to depend on interfaces they do not use.**

### ✅ Good Example:
```csharp
public interface IPrinter {
    void Print(Document doc);
}

public interface IScanner {
    void Scan(Document doc);
}
```

> Split interfaces into smaller ones, so implementing classes only depend on what they use.

---

## 🔹 D — Dependency Inversion Principle (DIP)

**High-level modules should not depend on low-level modules. Both should depend on abstractions.**

### ✅ Good Example:
```csharp
public interface IMessageSender {
    void Send(string message);
}

public class EmailSender : IMessageSender {
    public void Send(string message) {
        // Send email
    }
}

public class Notification {
    private readonly IMessageSender _sender;

    public Notification(IMessageSender sender) {
        _sender = sender;
    }

    public void Alert(string message) {
        _sender.Send(message);
    }
}
```

> `Notification` depends on `IMessageSender`, not a specific implementation like `EmailSender`.

---

## 📌 Summary

| Principle | Description |
|----------|-------------|
| SRP | One responsibility per class |
| OCP | Extend without modifying existing code |
| LSP | Subtypes must be substitutable |
| ISP | Interfaces should be specific to needs |
| DIP | Depend on abstractions, not concretions |

---
