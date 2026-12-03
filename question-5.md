# Understanding Access Modifiers in TypeScript OOP

## Introduction

When we create classes in TypeScript, some details should be open to everyone, while sensitive information needs protection. Think about a user profile on an app: anyone can view your username, but nobody should directly change your user ID or password. In TypeScript Object-Oriented Programming (OOP), **access modifiers** control who can read or edit class properties.

## Detailed Explanation with Code Examples

TypeScript gives us four simple keywords to manage access inside a class:

1. **`public` (Default):** Anyone can read or update this property inside or outside the class.
2. **`private`:** Only the class itself can access or change this property.
3. **`protected`:** Hidden from outside code, though sub-classes can still read it.
4. **`readonly`:** You can set the value once inside the `constructor`, and after that, nobody can modify it.

Here is a short and simple `User` class showing how they work:

```typescript
class User {
  public readonly id: number;
  public name: string;
  protected role: string;
  private password: string;

  constructor(id: number, name: string, role: string, password: string) {
    this.id = id; // Set once here
    this.name = name;
    this.role = role;
    this.password = password;
  }

  public showPassword(): string {
    return this.password; // Works inside the class
  }
}

const user = new User(1, "Tanvir", "Member", "pass123");
console.log(user.name);     // Works! ("Tanvir")
// user.id = 2;             // Error: 'id' is readonly
// console.log(user.role);  // Error: 'role' is protected
```

## Conclusion

Access modifiers (`public`, `private`, `protected`, and `readonly`) work like safety rules for your class data. They prevent accidental edits and keep your TypeScript code clean, safe, and easy to maintain.