# CIE-II Java (OOPs) Comprehensive Study Guide

---

# UNIT – III: Inheritance, Interface, Packages

---

## 1. INHERITANCE

### 1.1 Fundamentals of Inheritance

**Definition:**
Inheritance is a fundamental Object-Oriented Programming mechanism in Java that allows a new class (subclass/derived class) to acquire the properties and behaviors of an existing class (superclass/base class). It establishes an "IS-A" relationship between classes and enables code reusability by allowing subclasses to inherit fields and methods from their parent class.

**Core Concepts:**

- **Superclass (Parent Class):** The class whose members are inherited
- **Subclass (Child Class):** The class that inherits from another class
- **`extends` keyword:** Used to establish inheritance relationship
- **Single Inheritance:** Java supports only single class inheritance (one direct parent)
- **Multilevel Inheritance:** A class can inherit from a class that itself inherits from another class
- **Hierarchical Inheritance:** Multiple classes inherit from a single superclass

**Purpose & Justification:**

- Promotes code reusability by allowing derived classes to use parent class code
- Establishes a natural hierarchy between classes
- Supports polymorphism through method overriding
- Reduces code duplication and maintenance effort
- Models real-world relationships effectively

**How It Works:**
When a subclass extends a superclass, the JVM loads the superclass first, then the subclass. The subclass object contains all inherited members (except private members, which exist but are not directly accessible). Memory is allocated for both superclass and subclass fields. The constructor chain ensures proper initialization from top to bottom of the hierarchy.

**Practical Application:**

```java
// Superclass
class Animal {
    String name;

    void eat() {
        System.out.println(name + " is eating");
    }

    void sleep() {
        System.out.println(name + " is sleeping");
    }
}

// Subclass inheriting from Animal
class Dog extends Animal {
    String breed;

    void bark() {
        System.out.println(name + " is barking");
    }
}

// Multilevel Inheritance
class Puppy extends Dog {
    int age;

    void play() {
        System.out.println(name + " puppy is playing");
    }
}

// Usage
public class InheritanceDemo {
    public static void main(String[] args) {
        Dog dog = new Dog();
        dog.name = "Bruno";
        dog.breed = "Labrador";
        dog.eat();      // Inherited from Animal
        dog.sleep();    // Inherited from Animal
        dog.bark();     // Own method

        Puppy puppy = new Puppy();
        puppy.name = "Max";
        puppy.eat();    // Inherited from Animal (through Dog)
        puppy.bark();   // Inherited from Dog
        puppy.play();   // Own method
    }
}
```

**Types of Inheritance in Java:**

| Type         | Description                            | Support in Java                  |
| ------------ | -------------------------------------- | -------------------------------- |
| Single       | One subclass extends one superclass    | ✓ Supported                      |
| Multilevel   | Chain of inheritance (A → B → C)       | ✓ Supported                      |
| Hierarchical | Multiple classes extend one superclass | ✓ Supported                      |
| Multiple     | One class extends multiple classes     | ✗ Not supported (use interfaces) |
| Hybrid       | Combination of multiple types          | ✗ Not directly (use interfaces)  |

**Advantages:**

- Code reusability – avoids redundant code
- Extensibility – easy to add new features
- Data hiding through access modifiers
- Supports polymorphism
- Logical class hierarchy

**Disadvantages/Limitations:**

- Tight coupling between parent and child classes
- Changes in superclass affect all subclasses
- Cannot inherit from multiple classes (single inheritance only)
- Inherited methods may not be suitable for all subclasses
- Can lead to complex hierarchies if overused

---

### 1.2 Method Overloading

**Definition:**
Method overloading is a compile-time polymorphism mechanism in Java where multiple methods in the same class share the same name but differ in their parameter lists (number, type, or order of parameters). It allows a class to have multiple methods performing similar operations with different input types or quantities.

**Core Concepts:**

- **Compile-time Polymorphism:** Method resolution happens at compile time
- **Method Signature:** Combination of method name and parameter list
- **Static Binding:** Compiler determines which method to call based on arguments

**Purpose & Justification:**

- Improves code readability by using intuitive method names
- Provides flexibility in method invocation
- Reduces complexity by avoiding multiple method names for similar operations
- Supports type conversion and varying argument counts

**How It Works:**
The Java compiler differentiates overloaded methods based on their method signatures. During compilation, the compiler matches the method call arguments with the available method signatures and binds the call to the appropriate method. Return type alone cannot distinguish overloaded methods.

**Practical Application:**

```java
class Calculator {
    // Overloaded add methods

    // Two integers
    int add(int a, int b) {
        return a + b;
    }

    // Three integers
    int add(int a, int b, int c) {
        return a + b + c;
    }

    // Two doubles
    double add(double a, double b) {
        return a + b;
    }

    // Different order of parameters
    String add(String s, int n) {
        return s + n;
    }

    String add(int n, String s) {
        return n + s;
    }
}

public class OverloadingDemo {
    public static void main(String[] args) {
        Calculator calc = new Calculator();

        System.out.println(calc.add(10, 20));         // Calls add(int, int)
        System.out.println(calc.add(10, 20, 30));     // Calls add(int, int, int)
        System.out.println(calc.add(10.5, 20.5));     // Calls add(double, double)
        System.out.println(calc.add("Value: ", 100)); // Calls add(String, int)
        System.out.println(calc.add(100, " items"));  // Calls add(int, String)
    }
}
```

**Rules for Method Overloading:**

| Valid Overloading                  | Invalid Overloading             |
| ---------------------------------- | ------------------------------- |
| Different number of parameters     | Different return type only      |
| Different data types of parameters | Different access modifiers only |
| Different order of parameters      | Different exception throws only |

**Advantages:**

- Increases program readability
- Provides cleaner API design
- Supports compile-time type checking
- Allows default parameter simulation
- Reduces method naming complexity

**Disadvantages/Limitations:**

- Can cause confusion if overused
- Automatic type promotion may lead to ambiguity
- Cannot overload based on return type alone
- Increases class complexity with many overloaded methods

---

### 1.3 Method Overriding

**Definition:**
Method overriding is a runtime polymorphism mechanism in Java where a subclass provides a specific implementation for a method that is already defined in its superclass. The overriding method must have the same name, return type (or covariant), and parameter list as the method in the parent class.

**Core Concepts:**

- **Runtime Polymorphism:** Method resolution happens at runtime
- **Dynamic Method Dispatch:** JVM determines which method to execute based on object type
- **@Override Annotation:** Optional but recommended annotation to indicate overriding

**Purpose & Justification:**

- Allows subclass to provide specialized behavior
- Enables polymorphic behavior through superclass references
- Supports the "Open-Closed Principle" – open for extension, closed for modification
- Facilitates runtime flexibility in method execution

**How It Works:**
When an overridden method is called through a superclass reference, the JVM uses dynamic method dispatch to determine the actual object type at runtime and invokes the appropriate subclass method. The method table (vtable) is used by JVM to resolve the correct method.

**Practical Application:**

```java
class Shape {
    void draw() {
        System.out.println("Drawing a shape");
    }

    double area() {
        return 0;
    }
}

class Circle extends Shape {
    double radius;

    Circle(double radius) {
        this.radius = radius;
    }

    @Override
    void draw() {
        System.out.println("Drawing a circle with radius: " + radius);
    }

    @Override
    double area() {
        return Math.PI * radius * radius;
    }
}

class Rectangle extends Shape {
    double length, width;

    Rectangle(double length, double width) {
        this.length = length;
        this.width = width;
    }

    @Override
    void draw() {
        System.out.println("Drawing a rectangle: " + length + " x " + width);
    }

    @Override
    double area() {
        return length * width;
    }
}

public class OverridingDemo {
    public static void main(String[] args) {
        Shape s1 = new Circle(5.0);
        Shape s2 = new Rectangle(4.0, 6.0);

        s1.draw();  // Output: Drawing a circle with radius: 5.0
        s2.draw();  // Output: Drawing a rectangle: 4.0 x 6.0

        System.out.println("Circle area: " + s1.area());
        System.out.println("Rectangle area: " + s2.area());
    }
}
```

**Rules for Method Overriding:**

| Rule             | Description                           |
| ---------------- | ------------------------------------- |
| Method signature | Must be exactly the same              |
| Return type      | Same or covariant (subtype)           |
| Access modifier  | Same or less restrictive              |
| Exception        | Same, subclass, or no exception       |
| static methods   | Cannot be overridden (hidden instead) |
| final methods    | Cannot be overridden                  |
| private methods  | Cannot be overridden (not inherited)  |

**Comparison: Overloading vs Overriding:**

| Aspect          | Overloading                     | Overriding                 |
| --------------- | ------------------------------- | -------------------------- |
| Definition      | Same name, different parameters | Same signature in subclass |
| Polymorphism    | Compile-time (Static)           | Runtime (Dynamic)          |
| Inheritance     | Not required                    | Required                   |
| Return type     | Can be different                | Must be same or covariant  |
| Parameters      | Must be different               | Must be same               |
| Access modifier | No restriction                  | Cannot be more restrictive |
| Binding         | Static binding                  | Dynamic binding            |

**Advantages:**

- Enables runtime polymorphism
- Allows specific implementations in subclasses
- Supports extensibility without modifying existing code
- Facilitates generic programming

**Disadvantages/Limitations:**

- Slight runtime overhead due to dynamic dispatch
- Can lead to confusion in complex hierarchies
- Overridden method must follow strict rules
- Breaking parent contract can cause issues

---

### 1.4 The `super` Keyword

**Definition:**
The `super` keyword in Java is a reference variable that refers to the immediate parent class object of the current instance. It is used to access superclass members (fields, methods, and constructors) that are hidden or overridden by the subclass.

**Core Concepts:**

- **Immediate Parent Reference:** `super` always refers to the direct parent class
- **Constructor Chaining:** `super()` must be the first statement in subclass constructor
- **Member Access:** Access hidden fields or call overridden methods

**Purpose & Justification:**

- Resolves ambiguity when subclass has same-named members
- Enables calling parent class constructors for proper initialization
- Allows extending parent method behavior instead of completely replacing it
- Maintains connection with parent class functionality

**How It Works:**
The `super` keyword is resolved at compile time for field access and at runtime for method calls. When `super()` is called, the JVM ensures the parent class is fully initialized before the subclass. The compiler implicitly adds `super()` if no explicit call exists.

**Practical Application:**

```java
class Vehicle {
    String brand;
    int speed;

    Vehicle() {
        System.out.println("Vehicle constructor called");
    }

    Vehicle(String brand) {
        this.brand = brand;
        System.out.println("Vehicle parameterized constructor");
    }

    void display() {
        System.out.println("Brand: " + brand);
    }

    void start() {
        System.out.println("Vehicle is starting");
    }
}

class Car extends Vehicle {
    String model;
    String brand;  // Hiding parent's brand

    Car(String brand, String model) {
        super(brand);  // Calling parent constructor - MUST be first statement
        this.brand = "Car-" + brand;
        this.model = model;
    }

    void display() {
        super.display();  // Calling parent's display method
        System.out.println("Model: " + model);
        System.out.println("This brand: " + this.brand);
        System.out.println("Super brand: " + super.brand);  // Accessing parent's brand
    }

    @Override
    void start() {
        super.start();  // Extend parent behavior
        System.out.println("Car engine started with key");
    }
}

public class SuperDemo {
    public static void main(String[] args) {
        Car car = new Car("Toyota", "Camry");
        car.display();
        car.start();
    }
}
```

**Output:**

```
Vehicle parameterized constructor
Brand: Toyota
Model: Camry
This brand: Car-Toyota
Super brand: Toyota
Vehicle is starting
Car engine started with key
```

**Uses of `super` Keyword:**

| Usage                   | Syntax                     | Purpose                 |
| ----------------------- | -------------------------- | ----------------------- |
| Call parent constructor | `super()` or `super(args)` | Initialize parent class |
| Access parent field     | `super.fieldName`          | Access hidden field     |
| Call parent method      | `super.methodName()`       | Call overridden method  |

**Advantages:**

- Resolves naming conflicts between parent and child
- Ensures proper constructor chaining
- Allows reusing and extending parent functionality
- Maintains inheritance chain integrity

**Disadvantages/Limitations:**

- Cannot access grandparent class directly (only immediate parent)
- `super()` must be the first statement in constructor
- Cannot be used in static context
- May indicate design issues if overused

---

### 1.5 Using `final` Keyword

**Definition:**
The `final` keyword in Java is a non-access modifier that restricts modification of variables, methods, and classes. When applied, it makes variables constant, prevents method overriding, and prohibits class inheritance.

**Core Concepts:**

- **Final Variable:** Value cannot be changed after initialization
- **Final Method:** Cannot be overridden by subclasses
- **Final Class:** Cannot be extended/inherited
- **Blank Final:** Uninitialized final variable (must be initialized in constructor)

**Purpose & Justification:**

- Ensures immutability and thread safety
- Protects critical methods from modification
- Prevents inheritance for security or design reasons
- Improves performance through compiler optimizations

**How It Works:**
For variables, the JVM ensures the value is assigned only once. For methods, the compiler prevents any override attempts in subclasses. For classes, the compiler rejects any extension attempts. Final variables are often inlined by the compiler for optimization.

**Practical Application:**

```java
// Final class - cannot be inherited
final class Constants {
    // Final variables - constants
    public static final double PI = 3.14159;
    public static final String APP_NAME = "MyApplication";
}

class Parent {
    // Final method - cannot be overridden
    final void criticalOperation() {
        System.out.println("This method cannot be overridden");
    }

    void normalMethod() {
        System.out.println("This can be overridden");
    }
}

class Child extends Parent {
    // This would cause compile error:
    // void criticalOperation() { }  // Cannot override final method

    @Override
    void normalMethod() {
        System.out.println("Overridden in Child");
    }
}

// Blank final variable example
class Student {
    final int rollNo;  // Blank final
    final String name;

    Student(int rollNo, String name) {
        this.rollNo = rollNo;   // Must initialize in constructor
        this.name = name;
    }
}

public class FinalDemo {
    public static void main(String[] args) {
        // Final local variable
        final int MAX_VALUE = 100;
        // MAX_VALUE = 200;  // Compile error - cannot modify

        // Final reference variable
        final StringBuilder sb = new StringBuilder("Hello");
        sb.append(" World");  // OK - modifying object, not reference
        // sb = new StringBuilder("New");  // Error - cannot change reference

        System.out.println("PI: " + Constants.PI);
        System.out.println("StringBuilder: " + sb);

        Student student = new Student(101, "John");
        System.out.println("Roll No: " + student.rollNo);
    }
}
```

**Final Keyword Applications:**

| Applied To | Effect                         | Example                              |
| ---------- | ------------------------------ | ------------------------------------ |
| Variable   | Constant value                 | `final int X = 10;`                  |
| Reference  | Reference cannot change        | `final List list = new ArrayList();` |
| Method     | Cannot be overridden           | `final void show() {}`               |
| Class      | Cannot be inherited            | `final class Utility {}`             |
| Parameter  | Parameter cannot be reassigned | `void method(final int x) {}`        |

**Advantages:**

- Ensures immutability
- Thread safety for constants
- Prevents unintended inheritance/overriding
- JVM optimization opportunities
- Clear code intent

**Disadvantages/Limitations:**

- Reduces flexibility
- Cannot modify final variables even when needed
- Final classes cannot be extended for customization
- Over-use can lead to rigid design

---

## 2. INTERFACE

### 2.1 Fundamentals of Interface

**Definition:**
An interface in Java is a reference type that defines a contract of abstract methods that implementing classes must fulfill. It represents a completely abstract type that specifies what a class must do without defining how it should do it, enabling loose coupling and multiple inheritance of behavior.

**Core Concepts:**

- **Abstract Methods:** All methods are implicitly `public abstract` (before Java 8)
- **Constants:** All variables are implicitly `public static final`
- **Multiple Inheritance:** A class can implement multiple interfaces
- **Default Methods:** Concrete methods with `default` keyword (Java 8+)
- **Static Methods:** Static methods in interfaces (Java 8+)

**Purpose & Justification:**

- Achieves complete abstraction
- Enables multiple inheritance of type
- Supports loose coupling and polymorphism
- Defines contracts for classes to follow
- Facilitates callback mechanisms

**How It Works:**
Interfaces are loaded by the JVM like classes but cannot be instantiated directly. When a class implements an interface, it must provide concrete implementations for all abstract methods. The JVM uses interface method tables to resolve method calls at runtime.

**Practical Application:**

```java
// Interface definition
interface Drawable {
    // Constant (public static final by default)
    int DEFAULT_SIZE = 100;

    // Abstract method (public abstract by default)
    void draw();

    // Default method (Java 8+)
    default void display() {
        System.out.println("Displaying drawable object");
    }

    // Static method (Java 8+)
    static void info() {
        System.out.println("Drawable interface v1.0");
    }
}

interface Colorable {
    void setColor(String color);
    String getColor();
}

// Class implementing interface
class Circle implements Drawable {
    private int radius;

    Circle(int radius) {
        this.radius = radius;
    }

    @Override
    public void draw() {
        System.out.println("Drawing circle with radius: " + radius);
    }
}

public class InterfaceDemo {
    public static void main(String[] args) {
        Circle circle = new Circle(50);
        circle.draw();
        circle.display();  // Default method

        Drawable.info();  // Static method
        System.out.println("Default size: " + Drawable.DEFAULT_SIZE);
    }
}
```

**Comparison: Interface vs Abstract Class:**

| Feature              | Interface                 | Abstract Class        |
| -------------------- | ------------------------- | --------------------- |
| Methods              | Abstract, default, static | Abstract and concrete |
| Variables            | public static final only  | Any type              |
| Multiple inheritance | Supported                 | Not supported         |
| Constructor          | Not allowed               | Allowed               |
| Access modifiers     | public only (methods)     | Any                   |
| Keyword              | `implements`              | `extends`             |
| Instantiation        | Cannot instantiate        | Cannot instantiate    |

**Advantages:**

- Achieves 100% abstraction
- Enables multiple inheritance
- Loose coupling between components
- Supports polymorphism
- Easy to test and mock

**Disadvantages/Limitations:**

- Cannot have constructors
- Cannot have instance variables (only constants)
- All implementing classes must implement all methods
- Adding new methods can break existing implementations

---

### 2.2 Creating an Interface

**Definition:**
Creating an interface in Java involves declaring a reference type using the `interface` keyword that contains abstract method signatures, constants, default methods, and static methods. The interface defines a contract that specifies the behavior that implementing classes must provide.

**Core Concepts:**

- **Interface Declaration:** Uses `interface` keyword
- **Method Signatures:** Abstract methods without body
- **Constants:** Variables are implicitly `public static final`
- **Access Modifiers:** Interfaces can be `public` or package-private

**Purpose & Justification:**

- Establishes behavioral contracts
- Defines capabilities that classes can possess
- Separates specification from implementation
- Enables design by contract

**How It Works:**
The Java compiler processes interface declarations and creates `.class` files similar to classes. Interface methods are stored in a method table. When compiled, all methods are marked as `public abstract` and all variables as `public static final`.

**Practical Application:**

```java
// Basic interface
interface Printable {
    void print();
}

// Interface with multiple methods and constants
interface Vehicle {
    // Constants
    int MAX_SPEED = 200;
    String FUEL_TYPE = "Petrol";

    // Abstract methods
    void start();
    void stop();
    void accelerate(int speed);

    // Default method (Java 8+)
    default void horn() {
        System.out.println("Beep beep!");
    }

    // Static method (Java 8+)
    static void displayInfo() {
        System.out.println("Vehicle Interface");
    }

    // Private method for internal use (Java 9+)
    private void internalCheck() {
        System.out.println("Internal check");
    }
}

// Functional interface (single abstract method)
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
}

// Interface extending another interface
interface ElectricVehicle extends Vehicle {
    void charge();
    int getBatteryLevel();
}

public class CreateInterfaceDemo {
    public static void main(String[] args) {
        Vehicle.displayInfo();  // Static method call
        System.out.println("Max speed: " + Vehicle.MAX_SPEED);
    }
}
```

**Interface Member Modifiers:**

| Member Type      | Implicit Modifiers    | Explicit Allowed    |
| ---------------- | --------------------- | ------------------- |
| Variables        | `public static final` | None others         |
| Abstract methods | `public abstract`     | None others         |
| Default methods  | `public`              | None others         |
| Static methods   | `public`              | `private` (Java 9+) |
| Private methods  | `private`             | N/A (Java 9+)       |

**Advantages:**

- Clean separation of concerns
- Easy to understand contracts
- Enables functional programming with SAM interfaces
- Supports interface inheritance

**Disadvantages/Limitations:**

- Cannot include instance state
- All fields must be constants
- Design must be carefully planned upfront

---

### 2.3 Implementing an Interface

**Definition:**
Implementing an interface in Java means a class agrees to perform the specific behaviors defined by the interface by using the `implements` keyword and providing concrete implementations for all abstract methods. The implementing class must fulfill the entire contract specified by the interface.

**Core Concepts:**

- **`implements` Keyword:** Used to establish implementation relationship
- **Method Implementation:** All abstract methods must be implemented
- **Access Modifier:** Implemented methods must be `public`
- **Contract Fulfillment:** Class must provide all required behaviors

**Purpose & Justification:**

- Binds a class to a specific contract
- Enables polymorphism through interface types
- Allows classes to acquire multiple capabilities
- Separates what from how

**How It Works:**
When a class implements an interface, the compiler ensures all abstract methods have concrete implementations. At runtime, method calls on interface references are resolved through dynamic dispatch to the actual implementing class methods.

**Practical Application:**

```java
interface Animal {
    void eat();
    void sleep();
    void makeSound();
}

interface Pet {
    void play();
    String getName();
}

// Single interface implementation
class Lion implements Animal {
    @Override
    public void eat() {
        System.out.println("Lion eats meat");
    }

    @Override
    public void sleep() {
        System.out.println("Lion sleeps in den");
    }

    @Override
    public void makeSound() {
        System.out.println("Lion roars");
    }
}

// Multiple interface implementation
class Dog implements Animal, Pet {
    private String name;

    Dog(String name) {
        this.name = name;
    }

    // Animal interface methods
    @Override
    public void eat() {
        System.out.println(name + " eats dog food");
    }

    @Override
    public void sleep() {
        System.out.println(name + " sleeps in bed");
    }

    @Override
    public void makeSound() {
        System.out.println(name + " barks");
    }

    // Pet interface methods
    @Override
    public void play() {
        System.out.println(name + " plays fetch");
    }

    @Override
    public String getName() {
        return name;
    }
}

public class ImplementInterfaceDemo {
    public static void main(String[] args) {
        Animal lion = new Lion();
        lion.eat();
        lion.makeSound();

        Dog dog = new Dog("Buddy");
        dog.eat();
        dog.play();

        // Polymorphism
        Animal animalRef = dog;
        animalRef.makeSound();  // Dog's implementation

        Pet petRef = dog;
        petRef.play();  // Dog's implementation
    }
}
```

**Advantages:**

- Enforces consistent behavior
- Enables polymorphic code
- Supports multiple interfaces
- Clear contract definition

**Disadvantages/Limitations:**

- Must implement all methods (or be abstract)
- Methods must be public
- Cannot selectively implement methods

---

### 2.4 Using Interface References

**Definition:**
An interface reference is a reference variable of an interface type that can hold objects of any class implementing that interface. It enables polymorphism by allowing the same reference to point to different implementing class objects and invoke their specific implementations.

**Core Concepts:**

- **Polymorphic Reference:** One interface type, many implementations
- **Dynamic Binding:** Actual method determined at runtime
- **Type Compatibility:** Any implementing class object is compatible
- **Upcasting:** Implicitly casting to interface type

**Purpose & Justification:**

- Achieves loose coupling
- Enables writing flexible and reusable code
- Supports dependency injection patterns
- Facilitates testing with mock implementations

**How It Works:**
Interface references use dynamic method dispatch at runtime. The JVM maintains a method table for each class, and when a method is called through an interface reference, the JVM looks up the actual implementation based on the object's runtime type.

**Practical Application:**

```java
interface Payment {
    void processPayment(double amount);
    String getPaymentMethod();
}

class CreditCardPayment implements Payment {
    private String cardNumber;

    CreditCardPayment(String cardNumber) {
        this.cardNumber = cardNumber;
    }

    @Override
    public void processPayment(double amount) {
        System.out.println("Processing credit card payment of $" + amount);
        System.out.println("Card: ****" + cardNumber.substring(cardNumber.length() - 4));
    }

    @Override
    public String getPaymentMethod() {
        return "Credit Card";
    }
}

class PayPalPayment implements Payment {
    private String email;

    PayPalPayment(String email) {
        this.email = email;
    }

    @Override
    public void processPayment(double amount) {
        System.out.println("Processing PayPal payment of $" + amount);
        System.out.println("Account: " + email);
    }

    @Override
    public String getPaymentMethod() {
        return "PayPal";
    }
}

class UPIPayment implements Payment {
    private String upiId;

    UPIPayment(String upiId) {
        this.upiId = upiId;
    }

    @Override
    public void processPayment(double amount) {
        System.out.println("Processing UPI payment of $" + amount);
        System.out.println("UPI ID: " + upiId);
    }

    @Override
    public String getPaymentMethod() {
        return "UPI";
    }
}

class PaymentProcessor {
    // Method using interface reference as parameter
    public void process(Payment payment, double amount) {
        System.out.println("Using: " + payment.getPaymentMethod());
        payment.processPayment(amount);
        System.out.println("---");
    }
}

public class InterfaceReferenceDemo {
    public static void main(String[] args) {
        // Interface references holding different implementations
        Payment payment1 = new CreditCardPayment("1234567890123456");
        Payment payment2 = new PayPalPayment("user@email.com");
        Payment payment3 = new UPIPayment("user@upi");

        PaymentProcessor processor = new PaymentProcessor();

        // Same method call, different behaviors
        processor.process(payment1, 100.00);
        processor.process(payment2, 250.50);
        processor.process(payment3, 75.25);

        // Array of interface references
        Payment[] payments = {payment1, payment2, payment3};
        for (Payment p : payments) {
            System.out.println("Method: " + p.getPaymentMethod());
        }
    }
}
```

**Advantages:**

- Enables polymorphic programming
- Loose coupling between components
- Easy to add new implementations
- Simplifies testing with mock objects
- Supports dependency injection

**Disadvantages/Limitations:**

- Can only access interface methods
- Cannot access implementing class-specific methods directly
- Requires downcasting for specific operations
- May hide implementation details too much

---

### 2.5 Implementing Multiple Interfaces

**Definition:**
Implementing multiple interfaces in Java allows a single class to inherit and fulfill contracts from more than one interface using a comma-separated list after the `implements` keyword. This mechanism provides Java's solution for achieving multiple inheritance of type and behavior.

**Core Concepts:**

- **Multiple Implementation:** Single class, multiple interfaces
- **Contract Fulfillment:** Must implement all methods from all interfaces
- **Diamond Problem Resolution:** Handled through explicit override
- **Flexibility:** Class can be treated as any of its interface types

**Purpose & Justification:**

- Achieves multiple inheritance safely
- Allows classes to have multiple capabilities
- Supports composition of behaviors
- Enables role-based object modeling

**How It Works:**
When a class implements multiple interfaces, the compiler ensures all abstract methods from all interfaces are implemented. For default method conflicts (same method in multiple interfaces), the class must override the method to resolve ambiguity.

**Practical Application:**

```java
interface Flyable {
    void fly();

    default void land() {
        System.out.println("Landing...");
    }
}

interface Swimmable {
    void swim();

    default void land() {
        System.out.println("Coming to shore...");
    }
}

interface Walkable {
    void walk();
}

// Implementing multiple interfaces
class Duck implements Flyable, Swimmable, Walkable {

    @Override
    public void fly() {
        System.out.println("Duck is flying");
    }

    @Override
    public void swim() {
        System.out.println("Duck is swimming");
    }

    @Override
    public void walk() {
        System.out.println("Duck is walking");
    }

    // Must override to resolve conflict (both interfaces have land())
    @Override
    public void land() {
        Flyable.super.land();  // Call Flyable's land()
        Swimmable.super.land();  // Call Swimmable's land()
        System.out.println("Duck has landed");
    }
}

class Airplane implements Flyable {
    @Override
    public void fly() {
        System.out.println("Airplane is flying at high altitude");
    }
}

class Fish implements Swimmable {
    @Override
    public void swim() {
        System.out.println("Fish is swimming");
    }
}

public class MultipleInterfaceDemo {
    public static void main(String[] args) {
        Duck duck = new Duck();

        // Using as Flyable
        Flyable flyable = duck;
        flyable.fly();

        // Using as Swimmable
        Swimmable swimmable = duck;
        swimmable.swim();

        // Using as Walkable
        Walkable walkable = duck;
        walkable.walk();

        // Conflict resolution
        duck.land();

        // Polymorphic array
        Flyable[] flyingThings = {duck, new Airplane()};
        for (Flyable f : flyingThings) {
            f.fly();
        }
    }
}
```

**Handling Default Method Conflicts:**

```java
interface A {
    default void show() {
        System.out.println("A's show");
    }
}

interface B {
    default void show() {
        System.out.println("B's show");
    }
}

class C implements A, B {
    // Must override to resolve conflict
    @Override
    public void show() {
        A.super.show();  // Choose A's implementation
        // Or B.super.show();  // Choose B's implementation
        // Or provide entirely new implementation
    }
}
```

**Advantages:**

- Enables multiple inheritance of behavior
- Flexible object modeling
- Single class, multiple type identities
- Supports role-based programming

**Disadvantages/Limitations:**

- Must resolve default method conflicts
- All methods must be implemented
- Can increase complexity
- Potential for method signature conflicts

---

## 3. PACKAGE

### 3.1 Fundamentals of Package

**Definition:**
A package in Java is a namespace mechanism that organizes related classes and interfaces into a single container for modular programming and access protection. It provides a way to group related types, prevent naming conflicts, and control access to classes through package-level visibility.

**Core Concepts:**

- **Namespace:** Unique identifier for a group of classes
- **Directory Structure:** Package name maps to folder hierarchy
- **Access Control:** Package-private (default) access level
- **Naming Convention:** Reverse domain name (e.g., `com.company.project`)

**Purpose & Justification:**

- Organizes large codebases logically
- Prevents class name conflicts
- Provides access control mechanisms
- Supports modular development
- Enables code reusability across projects

**How It Works:**
When Java compiles a class with a package declaration, it expects the source file to be in a directory matching the package structure. The JVM uses the package name along with class name to uniquely identify classes. The classpath is used to locate packages at runtime.

**Practical Application:**

```java
// File: com/example/model/Student.java
package com.example.model;

public class Student {
    private int id;
    private String name;

    public Student(int id, String name) {
        this.id = id;
        this.name = name;
    }

    public void display() {
        System.out.println("ID: " + id + ", Name: " + name);
    }
}

// File: com/example/util/Validator.java
package com.example.util;

public class Validator {
    public static boolean isValidName(String name) {
        return name != null && !name.trim().isEmpty();
    }

    public static boolean isValidId(int id) {
        return id > 0;
    }
}

// File: com/example/main/Application.java
package com.example.main;

import com.example.model.Student;
import com.example.util.Validator;

public class Application {
    public static void main(String[] args) {
        if (Validator.isValidId(101) && Validator.isValidName("John")) {
            Student student = new Student(101, "John");
            student.display();
        }
    }
}
```

**Package Structure Example:**

```
project/
└── com/
    └── example/
        ├── model/
        │   └── Student.java
        ├── util/
        │   └── Validator.java
        └── main/
            └── Application.java
```

**Built-in Java Packages:**

| Package       | Description                                  |
| ------------- | -------------------------------------------- |
| `java.lang`   | Fundamental classes (automatically imported) |
| `java.util`   | Collections, date/time, utilities            |
| `java.io`     | Input/output classes                         |
| `java.net`    | Networking classes                           |
| `java.sql`    | Database access                              |
| `java.awt`    | GUI components                               |
| `javax.swing` | Advanced GUI components                      |

**Advantages:**

- Logical organization of code
- Prevents naming conflicts
- Access control at package level
- Modular code structure
- Easier maintenance

**Disadvantages/Limitations:**

- Directory structure must match package name
- Deep nesting can be cumbersome
- Package-private access is limited to same package only
- Refactoring packages can be complex

---

### 3.2 Importing Packages

**Definition:**
Importing packages in Java is the mechanism of making classes from other packages accessible in the current source file using the `import` statement. It allows using classes from different packages without specifying their fully qualified names each time.

**Core Concepts:**

- **Single Class Import:** `import package.ClassName;`
- **Wildcard Import:** `import package.*;`
- **Static Import:** `import static package.ClassName.member;`
- **Fully Qualified Name:** Alternative to import statement

**Purpose & Justification:**

- Simplifies code by avoiding full package names
- Improves code readability
- Enables using classes from standard library and third-party libraries
- Allows selective or complete package access

**How It Works:**
The `import` statement is processed at compile time. It does not load classes into memory; it merely informs the compiler where to find the referenced classes. At runtime, the JVM loads classes as needed using the classpath.

**Practical Application:**

```java
// Single class import
import java.util.ArrayList;
import java.util.HashMap;

// Wildcard import - imports all public classes from package
import java.io.*;

// Static import - imports static members
import static java.lang.Math.PI;
import static java.lang.Math.sqrt;
import static java.lang.System.out;

// Custom package import
import com.example.model.Student;
import com.example.util.*;

public class ImportDemo {
    public static void main(String[] args) {
        // Using imported ArrayList
        ArrayList<String> list = new ArrayList<>();
        list.add("Java");
        list.add("Python");

        // Using imported HashMap
        HashMap<Integer, String> map = new HashMap<>();
        map.put(1, "One");

        // Using wildcard imported classes
        File file = new File("test.txt");
        BufferedReader reader;

        // Using static imports
        out.println("PI value: " + PI);  // Instead of System.out.println and Math.PI
        out.println("Square root of 16: " + sqrt(16));

        // Without import - fully qualified name
        java.util.Date date = new java.util.Date();
    }
}
```

**Import Statement Types:**

| Type            | Syntax                            | Effect                                |
| --------------- | --------------------------------- | ------------------------------------- |
| Single class    | `import pkg.Class;`               | Imports one specific class            |
| Wildcard        | `import pkg.*;`                   | Imports all public classes in package |
| Static single   | `import static pkg.Class.member;` | Imports one static member             |
| Static wildcard | `import static pkg.Class.*;`      | Imports all static members            |

**Import Rules and Best Practices:**

| Rule             | Description                                                                     |
| ---------------- | ------------------------------------------------------------------------------- |
| Position         | Must appear after package declaration, before class                             |
| `java.lang`      | Automatically imported, no explicit import needed                               |
| Subpackages      | Not included in wildcard (`java.util.*` doesn't include `java.util.concurrent`) |
| Naming conflicts | Use fully qualified name to resolve                                             |

**Advantages:**

- Cleaner, more readable code
- No need to type full package names
- Static imports simplify mathematical operations
- Wildcard imports reduce import statements

**Disadvantages/Limitations:**

- Wildcard imports can cause naming conflicts
- Wildcard imports hide which classes are actually used
- Static imports can reduce code clarity
- No way to import subpackages with wildcard

---

### 3.3 Creating User-Defined Packages

**Definition:**
Creating user-defined packages in Java involves organizing custom classes into named packages using the `package` statement as the first line of a source file. It allows developers to create modular, organized, and reusable code libraries following the standard package naming conventions.

**Core Concepts:**

- **Package Declaration:** `package packagename;` as first statement
- **Directory Mapping:** Package name must match folder structure
- **Naming Convention:** Lowercase, reverse domain name recommended
- **Compilation:** Use `-d` flag to specify output directory

**Purpose & Justification:**

- Organizes project-specific classes logically
- Creates reusable component libraries
- Establishes clear module boundaries
- Enables team collaboration without naming conflicts

**How It Works:**
When you declare a package, the Java compiler expects the source file to be in a matching directory structure. The `package` statement tells the compiler and JVM that the class belongs to a specific namespace. During compilation with `-d` option, the compiler creates the required directory structure.

**Practical Application:**

**Step 1: Create Package Structure**

```
myproject/
├── src/
│   └── com/
│       └── myapp/
│           ├── model/
│           │   ├── User.java
│           │   └── Product.java
│           ├── service/
│           │   └── UserService.java
│           └── util/
│               └── Helper.java
└── bin/
```

**Step 2: Define Classes in Packages**

```java
// File: src/com/myapp/model/User.java
package com.myapp.model;

public class User {
    private int id;
    private String username;
    private String email;

    public User(int id, String username, String email) {
        this.id = id;
        this.username = username;
        this.email = email;
    }

    // Getters
    public int getId() { return id; }
    public String getUsername() { return username; }
    public String getEmail() { return email; }

    @Override
    public String toString() {
        return "User{id=" + id + ", username='" + username + "', email='" + email + "'}";
    }
}

// File: src/com/myapp/model/Product.java
package com.myapp.model;

public class Product {
    private int productId;
    private String name;
    private double price;

    public Product(int productId, String name, double price) {
        this.productId = productId;
        this.name = name;
        this.price = price;
    }

    public void display() {
        System.out.println("Product: " + name + " - $" + price);
    }
}

// File: src/com/myapp/service/UserService.java
package com.myapp.service;

import com.myapp.model.User;
import java.util.ArrayList;
import java.util.List;

public class UserService {
    private List<User> users = new ArrayList<>();

    public void addUser(User user) {
        users.add(user);
        System.out.println("User added: " + user.getUsername());
    }

    public User findById(int id) {
        for (User user : users) {
            if (user.getId() == id) {
                return user;
            }
        }
        return null;
    }

    public List<User> getAllUsers() {
        return users;
    }
}

// File: src/com/myapp/util/Helper.java
package com.myapp.util;

public class Helper {
    public static String formatCurrency(double amount) {
        return String.format("$%.2f", amount);
    }

    public static boolean isValidEmail(String email) {
        return email != null && email.contains("@") && email.contains(".");
    }
}

// File: src/com/myapp/Main.java
package com.myapp;

import com.myapp.model.User;
import com.myapp.model.Product;
import com.myapp.service.UserService;
import com.myapp.util.Helper;

public class Main {
    public static void main(String[] args) {
        // Using classes from different packages
        UserService userService = new UserService();

        User user1 = new User(1, "john_doe", "john@example.com");
        User user2 = new User(2, "jane_doe", "jane@example.com");

        userService.addUser(user1);
        userService.addUser(user2);

        Product product = new Product(101, "Laptop", 999.99);
        product.display();

        System.out.println("Formatted: " + Helper.formatCurrency(999.99));
        System.out.println("Valid email: " + Helper.isValidEmail(user1.getEmail()));
    }
}
```

**Step 3: Compile and Run**

```bash
# Compile with package structure
javac -d bin src/com/myapp/model/*.java
javac -d bin -cp bin src/com/myapp/service/*.java
javac -d bin -cp bin src/com/myapp/util/*.java
javac -d bin -cp bin src/com/myapp/Main.java

# Run the main class
java -cp bin com.myapp.Main
```

**Access Modifiers with Packages:**

| Modifier    | Same Class | Same Package | Subclass | Other Package |
| ----------- | ---------- | ------------ | -------- | ------------- |
| `public`    | ✓          | ✓            | ✓        | ✓             |
| `protected` | ✓          | ✓            | ✓        | ✗             |
| _default_   | ✓          | ✓            | ✗        | ✗             |
| `private`   | ✓          | ✗            | ✗        | ✗             |

**Advantages:**

- Complete control over code organization
- Creates reusable libraries
- Supports team development
- Clear separation of concerns

**Disadvantages/Limitations:**

- Must maintain directory structure
- Compilation commands become complex
- Need to manage classpath properly
- Package refactoring requires file moves

---

---

# UNIT – IV: Exception Handling and Threads

---

## 1. EXCEPTION HANDLING

### 1.1 Fundamentals of Exception Handling

**Definition:**
Exception handling in Java is a powerful mechanism that handles runtime errors and exceptional conditions using `try`, `catch`, `throw`, `throws`, and `finally` keywords to maintain normal program flow. It separates error-handling code from regular code and provides a structured way to detect, handle, and recover from abnormal situations.

**Core Concepts:**

- **Exception:** An event that disrupts normal program execution
- **Try Block:** Code that might throw an exception
- **Catch Block:** Handles the exception
- **Finally Block:** Always executes regardless of exception
- **Throw:** Explicitly throws an exception
- **Throws:** Declares exceptions a method might throw

**Purpose & Justification:**

- Separates error handling from normal logic
- Prevents abrupt program termination
- Enables graceful recovery from errors
- Provides meaningful error information
- Maintains program stability and reliability

**How It Works:**
When an exception occurs in a try block, the JVM creates an exception object containing error details. It then searches for a matching catch block. If found, the catch block executes; otherwise, the exception propagates up the call stack. The finally block executes after try/catch regardless of exception occurrence.

**Practical Application:**

```java
public class ExceptionDemo {
    public static void main(String[] args) {
        // Basic try-catch
        try {
            int result = 10 / 0;  // ArithmeticException
            System.out.println("Result: " + result);
        } catch (ArithmeticException e) {
            System.out.println("Error: Division by zero!");
            System.out.println("Exception message: " + e.getMessage());
        }

        // Try-catch-finally
        try {
            int[] arr = {1, 2, 3};
            System.out.println(arr[5]);  // ArrayIndexOutOfBoundsException
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Error: Array index out of bounds");
        } finally {
            System.out.println("Finally block always executes");
        }

        // Multiple catch blocks
        try {
            String str = null;
            System.out.println(str.length());  // NullPointerException
        } catch (NullPointerException e) {
            System.out.println("Error: Null reference");
        } catch (Exception e) {
            System.out.println("Error: General exception");
        }

        System.out.println("Program continues after exception handling");
    }
}
```

**Exception Handling Keywords:**

| Keyword   | Purpose                                  | Example                          |
| --------- | ---------------------------------------- | -------------------------------- |
| `try`     | Encloses code that might throw exception | `try { risky code }`             |
| `catch`   | Handles specific exception type          | `catch(Exception e) { handle }`  |
| `finally` | Code that always executes                | `finally { cleanup }`            |
| `throw`   | Explicitly throws an exception           | `throw new Exception()`          |
| `throws`  | Declares method may throw exception      | `void method() throws Exception` |

**Advantages:**

- Clean separation of error handling
- Program doesn't crash unexpectedly
- Meaningful error messages
- Resource cleanup with finally
- Supports custom exceptions

**Disadvantages/Limitations:**

- Performance overhead
- Can be misused with empty catch blocks
- Checked exceptions require handling
- Can make code verbose

---

### 1.2 Exception Hierarchy

**Definition:**
The exception hierarchy in Java is a class structure rooted at `Throwable` that categorizes all errors and exceptions into a tree-like inheritance structure. It consists of two main branches: `Error` for serious JVM-level problems and `Exception` for application-level conditions that can be caught and handled.

**Core Concepts:**

- **Throwable:** Root class of all exceptions and errors
- **Error:** Serious problems (OutOfMemoryError, StackOverflowError)
- **Exception:** Recoverable conditions
- **RuntimeException:** Unchecked exceptions
- **Checked Exceptions:** Must be declared or caught

**Purpose & Justification:**

- Provides organized classification of problems
- Enables specific or general exception handling
- Differentiates recoverable from non-recoverable conditions
- Supports polymorphic exception handling

**How It Works:**
All throwable objects inherit from `Throwable`. When an exception is thrown, the JVM matches the exception type with catch block parameters using the "is-a" relationship. More specific catch blocks should appear before general ones to ensure proper handling.

**Exception Hierarchy Diagram:**

```
                    Throwable
                        |
          +-------------+-------------+
          |                           |
        Error                     Exception
          |                           |
    +-----+-----+           +---------+----------+
    |           |           |                    |
OutOfMemory  StackOverflow  RuntimeException  IOException
Error        Error              |             SQLException
                           +----+----+        ClassNotFoundException
                           |         |
               NullPointer  Arithmetic  ArrayIndexOutOf
               Exception    Exception   BoundsException
```

**Practical Application:**

```java
public class ExceptionHierarchyDemo {
    public static void main(String[] args) {
        // Catching specific exceptions first, then general
        try {
            int[] arr = new int[5];
            arr[10] = 50;  // ArrayIndexOutOfBoundsException
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Specific: Array index error");
        } catch (RuntimeException e) {
            System.out.println("General: Runtime exception");
        } catch (Exception e) {
            System.out.println("Most General: Any exception");
        }

        // Demonstrating exception types
        demonstrateExceptionTypes();
    }

    static void demonstrateExceptionTypes() {
        // Unchecked Exception (RuntimeException)
        try {
            String s = null;
            s.length();  // NullPointerException
        } catch (NullPointerException e) {
            System.out.println("Unchecked exception: " + e.getClass().getSimpleName());
        }

        // Checked Exception
        try {
            throw new java.io.IOException("File not found");
        } catch (java.io.IOException e) {
            System.out.println("Checked exception: " + e.getClass().getSimpleName());
        }
    }
}
```

**Exception Types Comparison:**

| Type                | Superclass       | Compile-time Check | Examples                                                                  |
| ------------------- | ---------------- | ------------------ | ------------------------------------------------------------------------- |
| Checked Exception   | Exception        | Required           | IOException, SQLException, ClassNotFoundException                         |
| Unchecked Exception | RuntimeException | Not required       | NullPointerException, ArithmeticException, ArrayIndexOutOfBoundsException |
| Error               | Error            | Not required       | OutOfMemoryError, StackOverflowError, VirtualMachineError                 |

**Advantages:**

- Organized exception classification
- Specific handling for specific problems
- Clear distinction between recoverable/non-recoverable
- Inheritance enables general handling

**Disadvantages/Limitations:**

- Hierarchy can be complex
- Choosing correct exception level requires knowledge
- Catching too general exceptions hides problems

---

### 1.3 Catching Subclass Exceptions

**Definition:**
Catching subclass exceptions in Java involves ordering catch blocks from most specific (subclass) to most general (superclass) to ensure proper exception handling. When multiple catch blocks are present, Java matches exceptions starting from the first catch block, so subclass exceptions must be caught before their superclass.

**Core Concepts:**

- **Catch Order:** Subclass first, superclass last
- **Compile Error:** Unreachable catch block if order is wrong
- **Polymorphism:** Superclass reference can catch subclass exceptions
- **Multi-catch:** Catching multiple exceptions in one block (Java 7+)

**Purpose & Justification:**

- Enables specific handling for specific exceptions
- Provides fallback general handling
- Prevents unreachable code
- Allows granular error recovery strategies

**How It Works:**
The JVM checks each catch block sequentially. The first catch block whose parameter type matches or is a superclass of the thrown exception is executed. If subclass comes after superclass, the subclass catch block becomes unreachable (compile error).

**Practical Application:**

```java
import java.io.*;

public class SubclassExceptionDemo {
    public static void main(String[] args) {
        // Correct order: specific to general
        try {
            int[] arr = new int[5];
            arr[10] = 100;  // ArrayIndexOutOfBoundsException
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Caught: ArrayIndexOutOfBoundsException");
        } catch (IndexOutOfBoundsException e) {
            System.out.println("Caught: IndexOutOfBoundsException");
        } catch (RuntimeException e) {
            System.out.println("Caught: RuntimeException");
        } catch (Exception e) {
            System.out.println("Caught: Exception");
        }

        // Multi-catch (Java 7+)
        try {
            String str = null;
            str.length();
        } catch (NullPointerException | IllegalArgumentException e) {
            System.out.println("Caught: " + e.getClass().getSimpleName());
        }

        // File exception hierarchy example
        try {
            FileReader reader = new FileReader("nonexistent.txt");
        } catch (FileNotFoundException e) {
            System.out.println("File not found - specific");
        } catch (IOException e) {
            System.out.println("IO Error - general");
        }
    }

    /*
    // WRONG ORDER - Compile Error
    static void wrongOrder() {
        try {
            int x = 10 / 0;
        } catch (Exception e) {
            // Catches everything
        } catch (ArithmeticException e) {
            // Unreachable - compile error!
        }
    }
    */
}
```

**Exception Catching Order Rules:**

| Rule            | Description                                     |
| --------------- | ----------------------------------------------- | --- |
| Subclass first  | More specific exceptions caught first           |
| Superclass last | General handler as fallback                     |
| Multi-catch     | Combine unrelated exceptions with `             | `   |
| No redundancy   | Exception already caught cannot be caught again |

**Advantages:**

- Precise exception handling
- Specific recovery strategies per exception type
- General fallback handling
- Cleaner code with multi-catch

**Disadvantages/Limitations:**

- Must know exception hierarchy
- Order mistakes cause compile errors
- Multi-catch cannot have subclass-superclass relation

---

### 1.4 Nested `try` Blocks

**Definition:**
Nested try blocks in Java is a technique where a try-catch block is placed inside another try block to handle different levels of exception handling granularity. It allows outer blocks to catch exceptions not handled by inner blocks and enables modular exception handling.

**Core Concepts:**

- **Inner try:** Handles specific, localized exceptions
- **Outer try:** Handles broader, general exceptions
- **Exception Propagation:** Unhandled inner exceptions propagate to outer
- **Scope:** Variables declared in inner try are not accessible in outer

**Purpose & Justification:**

- Handles multiple independent risky operations
- Provides layered exception handling
- Inner code can fail without affecting outer operations
- Enables partial success with graceful degradation

**How It Works:**
When an exception occurs in an inner try block and no matching catch exists, the exception propagates to the outer try block. If a match is found there, it's handled; otherwise, it propagates further up the call stack.

**Practical Application:**

```java
public class NestedTryDemo {
    public static void main(String[] args) {
        // Example 1: Basic nested try
        try {
            System.out.println("Outer try block started");

            try {
                System.out.println("Inner try block started");
                int result = 10 / 0;  // ArithmeticException
                System.out.println("This won't print");
            } catch (ArithmeticException e) {
                System.out.println("Inner catch: " + e.getMessage());
            }

            System.out.println("Outer try continues after inner handled");

            // Another operation that might fail
            int[] arr = new int[3];
            arr[5] = 100;  // ArrayIndexOutOfBoundsException

        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Outer catch: Array index error");
        } catch (Exception e) {
            System.out.println("Outer catch: General exception");
        }

        System.out.println("\n--- Example 2: Exception Propagation ---");

        // Example 2: Exception propagating from inner to outer
        try {
            System.out.println("Outer try");

            try {
                System.out.println("Inner try");
                String str = null;
                str.length();  // NullPointerException
            } catch (ArithmeticException e) {
                // This won't catch NullPointerException
                System.out.println("Inner catch: Arithmetic");
            }

        } catch (NullPointerException e) {
            System.out.println("Outer catch: NullPointer - propagated from inner");
        }

        System.out.println("\n--- Example 3: Multiple Levels ---");

        // Example 3: Multiple levels of nesting
        try {
            System.out.println("Level 1");

            try {
                System.out.println("Level 2");

                try {
                    System.out.println("Level 3");
                    int[] a = new int[2];
                    a[5] = 10;
                } catch (NullPointerException e) {
                    System.out.println("Level 3 catch: Null");
                }

            } catch (ArithmeticException e) {
                System.out.println("Level 2 catch: Arithmetic");
            }

        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Level 1 catch: Array error - propagated from Level 3");
        }

        System.out.println("Program completed successfully");
    }
}
```

**Output:**

```
Outer try block started
Inner try block started
Inner catch: / by zero
Outer try continues after inner handled
Outer catch: Array index error

--- Example 2: Exception Propagation ---
Outer try
Inner try
Outer catch: NullPointer - propagated from inner

--- Example 3: Multiple Levels ---
Level 1
Level 2
Level 3
Level 1 catch: Array error - propagated from Level 3
Program completed successfully
```

**Advantages:**

- Granular exception handling
- Partial operation completion
- Modular error management
- Clear separation of exception scopes

**Disadvantages/Limitations:**

- Can make code complex and hard to read
- Deep nesting reduces maintainability
- Variable scope limitations
- May indicate need for method extraction

---

### 1.5 Throwing an Exception

**Definition:**
Throwing an exception in Java is the explicit act of creating and raising an exception object using the `throw` keyword, followed by declaring that a method might throw exceptions using the `throws` clause. It allows methods to signal error conditions to calling code for handling.

**Core Concepts:**

- **`throw` Keyword:** Throws an exception object
- **`throws` Clause:** Declares exceptions a method may throw
- **Exception Object:** Instance of Throwable or its subclass
- **Re-throwing:** Catching and throwing again

**Purpose & Justification:**

- Signals error conditions to callers
- Delegates exception handling to appropriate level
- Creates custom error scenarios
- Enables method contract through throws declaration

**How It Works:**
When `throw` is executed, normal program flow stops, and the JVM looks for a catch block in the call stack. The `throws` clause informs the compiler and calling code about potential exceptions, enabling compile-time checking for checked exceptions.

**Practical Application:**

```java
// Custom exception class
class InvalidAgeException extends Exception {
    InvalidAgeException(String message) {
        super(message);
    }
}

class InsufficientFundsException extends Exception {
    private double amount;

    InsufficientFundsException(double amount) {
        super("Insufficient funds. Needed: $" + amount);
        this.amount = amount;
    }

    double getAmount() {
        return amount;
    }
}

public class ThrowDemo {

    // Method that throws checked exception
    static void validateAge(int age) throws InvalidAgeException {
        if (age < 0) {
            throw new InvalidAgeException("Age cannot be negative");
        }
        if (age < 18) {
            throw new InvalidAgeException("Must be 18 or older");
        }
        System.out.println("Age is valid: " + age);
    }

    // Method that throws unchecked exception
    static int divide(int a, int b) {
        if (b == 0) {
            throw new ArithmeticException("Cannot divide by zero");
        }
        return a / b;
    }

    // Method throwing multiple exceptions
    static void processData(String data) throws NullPointerException, IllegalArgumentException {
        if (data == null) {
            throw new NullPointerException("Data cannot be null");
        }
        if (data.isEmpty()) {
            throw new IllegalArgumentException("Data cannot be empty");
        }
        System.out.println("Processing: " + data);
    }

    // Banking example
    static void withdraw(double balance, double amount) throws InsufficientFundsException {
        if (amount > balance) {
            throw new InsufficientFundsException(amount - balance);
        }
        System.out.println("Withdrawal successful. New balance: $" + (balance - amount));
    }

    // Re-throwing exception
    static void method1() throws Exception {
        try {
            throw new Exception("Original exception");
        } catch (Exception e) {
            System.out.println("Caught in method1, re-throwing...");
            throw e;  // Re-throw
        }
    }

    public static void main(String[] args) {
        // Handling thrown exception
        try {
            validateAge(15);
        } catch (InvalidAgeException e) {
            System.out.println("Error: " + e.getMessage());
        }

        try {
            validateAge(25);
        } catch (InvalidAgeException e) {
            System.out.println("Error: " + e.getMessage());
        }

        // Unchecked exception - no throws declaration needed
        try {
            int result = divide(10, 0);
        } catch (ArithmeticException e) {
            System.out.println("Math error: " + e.getMessage());
        }

        // Banking exception
        try {
            withdraw(1000, 1500);
        } catch (InsufficientFundsException e) {
            System.out.println(e.getMessage());
        }

        // Re-throwing
        try {
            method1();
        } catch (Exception e) {
            System.out.println("Caught in main: " + e.getMessage());
        }
    }
}
```

**throw vs throws:**

| Aspect      | `throw`                 | `throws`                       |
| ----------- | ----------------------- | ------------------------------ |
| Purpose     | Throws an exception     | Declares exception possibility |
| Usage       | Inside method body      | In method signature            |
| Count       | One exception at a time | Multiple exceptions possible   |
| Followed by | Exception object        | Exception class name(s)        |
| Example     | `throw new Exception()` | `void m() throws Exception`    |

**Advantages:**

- Explicit error signaling
- Clean separation of error generation and handling
- Supports custom exceptions
- Compiler checking for checked exceptions

**Disadvantages/Limitations:**

- throws clause can propagate through many methods
- Checked exceptions add verbosity
- May lead to exception swallowing

---

### 1.6 The `Throwable` Class

**Definition:**
`Throwable` is the root class of Java's exception hierarchy from which all errors and exceptions must inherit. It provides essential methods for all throwable objects including `getMessage()`, `printStackTrace()`, `getCause()`, and supports exception chaining through constructors.

**Core Concepts:**

- **Root Class:** All exceptions/errors extend Throwable
- **Direct Subclasses:** Error and Exception
- **Stack Trace:** Records method call sequence
- **Chained Exceptions:** Link related exceptions

**Purpose & Justification:**

- Provides common interface for all throwables
- Enables stack trace information
- Supports exception chaining for root cause analysis
- Standardizes exception information access

**How It Works:**
When a Throwable is created, the JVM captures the current call stack. The `printStackTrace()` method displays this stack trace. Chained exceptions are linked through the cause parameter, allowing tracking of original exceptions.

**Practical Application:**

```java
public class ThrowableDemo {
    public static void main(String[] args) {
        // Basic Throwable methods
        try {
            throw new Exception("Something went wrong");
        } catch (Throwable t) {
            System.out.println("getMessage(): " + t.getMessage());
            System.out.println("toString(): " + t.toString());
            System.out.println("getClass(): " + t.getClass().getName());
            System.out.println("\nStack Trace:");
            t.printStackTrace();
        }

        System.out.println("\n--- Exception Chaining ---");

        // Exception chaining
        try {
            methodA();
        } catch (Exception e) {
            System.out.println("Main caught: " + e.getMessage());
            System.out.println("Cause: " + e.getCause());

            // Getting full chain
            Throwable cause = e;
            while (cause != null) {
                System.out.println("Chain: " + cause.getClass().getSimpleName()
                                   + " - " + cause.getMessage());
                cause = cause.getCause();
            }
        }

        System.out.println("\n--- Stack Trace Elements ---");

        // Accessing stack trace elements
        try {
            throw new RuntimeException("Test exception");
        } catch (RuntimeException e) {
            StackTraceElement[] stackTrace = e.getStackTrace();
            for (StackTraceElement element : stackTrace) {
                System.out.println("Class: " + element.getClassName());
                System.out.println("Method: " + element.getMethodName());
                System.out.println("Line: " + element.getLineNumber());
                System.out.println("---");
            }
        }
    }

    static void methodA() throws Exception {
        try {
            methodB();
        } catch (Exception e) {
            throw new Exception("Error in methodA", e);  // Chaining
        }
    }

    static void methodB() throws Exception {
        try {
            methodC();
        } catch (Exception e) {
            throw new Exception("Error in methodB", e);  // Chaining
        }
    }

    static void methodC() throws Exception {
        throw new Exception("Original error in methodC");
    }
}
```

**Important Throwable Methods:**

| Method                 | Description                    | Return Type         |
| ---------------------- | ------------------------------ | ------------------- |
| `getMessage()`         | Returns exception message      | String              |
| `toString()`           | Returns class name + message   | String              |
| `printStackTrace()`    | Prints stack trace to console  | void                |
| `getStackTrace()`      | Returns stack trace elements   | StackTraceElement[] |
| `getCause()`           | Returns cause exception        | Throwable           |
| `initCause(Throwable)` | Sets the cause                 | Throwable           |
| `fillInStackTrace()`   | Fills in execution stack trace | Throwable           |

**Advantages:**

- Common interface for all throwables
- Rich debugging information
- Exception chaining for root cause analysis
- Stack trace for debugging

**Disadvantages/Limitations:**

- Stack trace creation has performance cost
- Direct use of Throwable is discouraged
- Information might expose sensitive details

---

### 1.7 Using `finally` Block

**Definition:**
The `finally` block in Java is a code block that always executes after the try and catch blocks, regardless of whether an exception was thrown, caught, or even if a return statement was encountered. It guarantees cleanup code execution and is essential for resource management.

**Core Concepts:**

- **Guaranteed Execution:** Always runs (with few exceptions)
- **Cleanup Code:** Resource release, connection closing
- **After try/catch:** Executes after try and any catch block
- **Return Override:** Can affect return values

**Purpose & Justification:**

- Ensures critical cleanup code runs
- Prevents resource leaks
- Guarantees proper finalization
- Works even with return/throw statements

**How It Works:**
The JVM ensures the finally block executes after try/catch completes. Even if a return statement exists in try or catch, finally executes before the method returns. The only exceptions are `System.exit()` or JVM crash.

**Practical Application:**

```java
import java.io.*;

public class FinallyDemo {
    public static void main(String[] args) {
        // Basic finally - always executes
        try {
            System.out.println("Try block");
            int result = 10 / 2;
        } catch (ArithmeticException e) {
            System.out.println("Catch block");
        } finally {
            System.out.println("Finally block - cleanup code");
        }

        System.out.println("\n--- Finally with exception ---");

        // Finally with exception
        try {
            System.out.println("Try block");
            int result = 10 / 0;  // Exception
        } catch (ArithmeticException e) {
            System.out.println("Catch block: " + e.getMessage());
        } finally {
            System.out.println("Finally still executes");
        }

        System.out.println("\n--- Finally with return ---");

        // Finally with return
        System.out.println("Returned value: " + testReturn());

        System.out.println("\n--- Resource management ---");

        // Resource management example
        BufferedReader reader = null;
        try {
            reader = new BufferedReader(new StringReader("Hello\nWorld"));
            String line;
            while ((line = reader.readLine()) != null) {
                System.out.println("Read: " + line);
            }
        } catch (IOException e) {
            System.out.println("Error reading: " + e.getMessage());
        } finally {
            // Always close the reader
            if (reader != null) {
                try {
                    reader.close();
                    System.out.println("Reader closed in finally");
                } catch (IOException e) {
                    System.out.println("Error closing reader");
                }
            }
        }

        System.out.println("\n--- Try-with-resources (Java 7+) ---");

        // Modern approach: try-with-resources (automatically closes)
        try (BufferedReader autoReader = new BufferedReader(new StringReader("Auto\nClose"))) {
            String line;
            while ((line = autoReader.readLine()) != null) {
                System.out.println("Read: " + line);
            }
        } catch (IOException e) {
            System.out.println("Error: " + e.getMessage());
        }
        // autoReader is automatically closed here
    }

    static int testReturn() {
        try {
            System.out.println("Try - about to return 1");
            return 1;
        } catch (Exception e) {
            System.out.println("Catch - about to return 2");
            return 2;
        } finally {
            System.out.println("Finally executes before return");
            // Avoid returning from finally - bad practice
            // return 3;  // This would override try/catch return
        }
    }
}
```

**Finally Block Scenarios:**

| Scenario             | Finally Executes?   |
| -------------------- | ------------------- |
| No exception         | Yes                 |
| Exception caught     | Yes                 |
| Exception not caught | Yes                 |
| Return in try        | Yes (before return) |
| Return in catch      | Yes (before return) |
| System.exit() called | No                  |
| JVM crash            | No                  |

**Try-Finally vs Try-With-Resources:**

| Aspect                | try-finally     | try-with-resources |
| --------------------- | --------------- | ------------------ |
| Syntax                | Verbose         | Concise            |
| Resource closing      | Manual          | Automatic          |
| Multiple resources    | Complex         | Simple             |
| Exception suppression | Manual handling | Automatic          |
| Available since       | Java 1.0        | Java 7             |

**Advantages:**

- Guaranteed cleanup execution
- Prevents resource leaks
- Works with return statements
- Essential for proper resource management

**Disadvantages/Limitations:**

- Returning from finally is bad practice
- Can mask exceptions if finally throws
- Nested try in finally is verbose
- Try-with-resources is preferred for resources

---

### 1.8 Java's Built-in Exceptions

**Definition:**
Java's built-in exceptions are predefined exception classes in the Java API that handle common error conditions encountered during program execution. They are organized into checked exceptions (must be declared or caught) and unchecked exceptions (runtime exceptions that don't require explicit handling).

**Core Concepts:**

- **Checked Exceptions:** Compile-time checked, must be handled
- **Unchecked Exceptions:** Runtime exceptions, optional handling
- **Standard Library:** Part of java.lang and other packages
- **Descriptive Names:** Self-explanatory exception names

**Purpose & Justification:**

- Provides ready-to-use exceptions for common errors
- Standardizes error handling across applications
- Reduces need for custom exceptions
- Improves code readability and maintainability

**How It Works:**
Built-in exceptions are automatically thrown by the JVM or standard library methods when error conditions are detected. They carry meaningful messages and can be caught using standard try-catch mechanisms.

**Common Unchecked Exceptions (RuntimeException subclasses):**

| Exception                         | Cause                        | Example                   |
| --------------------------------- | ---------------------------- | ------------------------- |
| `NullPointerException`            | Null reference access        | `null.toString()`         |
| `ArithmeticException`             | Illegal arithmetic operation | `10 / 0`                  |
| `ArrayIndexOutOfBoundsException`  | Invalid array index          | `arr[100]`                |
| `StringIndexOutOfBoundsException` | Invalid string index         | `str.charAt(100)`         |
| `NumberFormatException`           | Invalid number conversion    | `Integer.parseInt("abc")` |
| `ClassCastException`              | Invalid type cast            | `(String) new Integer(5)` |
| `IllegalArgumentException`        | Invalid method argument      | `Thread.sleep(-1)`        |
| `IllegalStateException`           | Invalid object state         | Scanner used after close  |
| `NegativeArraySizeException`      | Negative array size          | `new int[-5]`             |

**Common Checked Exceptions:**

| Exception                    | Cause                 | Example                      |
| ---------------------------- | --------------------- | ---------------------------- |
| `IOException`                | I/O operation failure | File read/write errors       |
| `FileNotFoundException`      | File not found        | `new FileReader("x.txt")`    |
| `ClassNotFoundException`     | Class not found       | `Class.forName("X")`         |
| `SQLException`               | Database access error | DB query failure             |
| `InterruptedException`       | Thread interrupted    | `Thread.sleep()` interrupted |
| `CloneNotSupportedException` | Clone not supported   | `clone()` on non-Cloneable   |

**Practical Application:**

```java
import java.io.*;
import java.util.*;

public class BuiltInExceptionsDemo {
    public static void main(String[] args) {
        // 1. NullPointerException
        try {
            String str = null;
            int len = str.length();
        } catch (NullPointerException e) {
            System.out.println("NullPointerException: " + e.getMessage());
        }

        // 2. ArithmeticException
        try {
            int result = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("ArithmeticException: " + e.getMessage());
        }

        // 3. ArrayIndexOutOfBoundsException
        try {
            int[] arr = {1, 2, 3};
            int val = arr[10];
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("ArrayIndexOutOfBoundsException: " + e.getMessage());
        }

        // 4. NumberFormatException
        try {
            int num = Integer.parseInt("Hello");
        } catch (NumberFormatException e) {
            System.out.println("NumberFormatException: " + e.getMessage());
        }

        // 5. StringIndexOutOfBoundsException
        try {
            String s = "Hello";
            char c = s.charAt(100);
        } catch (StringIndexOutOfBoundsException e) {
            System.out.println("StringIndexOutOfBoundsException: " + e.getMessage());
        }

        // 6. ClassCastException
        try {
            Object obj = Integer.valueOf(10);
            String s = (String) obj;
        } catch (ClassCastException e) {
            System.out.println("ClassCastException: " + e.getMessage());
        }

        // 7. IllegalArgumentException
        try {
            Thread.sleep(-1000);
        } catch (IllegalArgumentException e) {
            System.out.println("IllegalArgumentException: " + e.getMessage());
        } catch (InterruptedException e) {
            // Required for Thread.sleep
        }

        // 8. IOException (Checked - must be caught or declared)
        try {
            FileReader file = new FileReader("nonexistent.txt");
        } catch (FileNotFoundException e) {
            System.out.println("FileNotFoundException: " + e.getMessage());
        }

        // 9. InputMismatchException
        try {
            Scanner scanner = new Scanner("Hello");
            int num = scanner.nextInt();
        } catch (InputMismatchException e) {
            System.out.println("InputMismatchException: Input doesn't match expected type");
        }

        // 10. NegativeArraySizeException
        try {
            int[] arr = new int[-5];
        } catch (NegativeArraySizeException e) {
            System.out.println("NegativeArraySizeException: " + e.getMessage());
        }
    }
}
```

**Advantages:**

- Ready-to-use, standardized exceptions
- Self-documenting exception names
- Consistent across Java applications
- Well-tested and reliable

**Disadvantages/Limitations:**

- May need custom exceptions for specific cases
- Some have generic messages
- Checked exceptions require handling code

---

## 2. THREADS

### 2.1 The `Thread` Class and `Runnable` Interface

**Definition:**
The `Thread` class in Java is a built-in class that represents a thread of execution, providing methods to create, start, and manage threads. The `Runnable` interface is a functional interface with a single `run()` method that defines the code to be executed by a thread.

**Core Concepts:**

- **Thread Class:** Extends to create thread; has built-in thread control methods
- **Runnable Interface:** Implements to define task; more flexible design
- **run() Method:** Contains code executed by thread
- **start() Method:** Creates new thread and calls run()

**Purpose & Justification:**

- Enables concurrent programming
- Thread class provides full thread control
- Runnable enables separation of task from thread management
- Runnable allows extending other classes
- Runnable supports thread pooling better

**How It Works:**
When `start()` is called, the JVM creates a new native thread and calls the `run()` method in that new thread context. The Thread class manages thread lifecycle while Runnable defines the task. A Thread object wraps a Runnable task.

**Practical Application:**

```java
// Method 1: Extending Thread class
class MyThread extends Thread {
    private String threadName;

    MyThread(String name) {
        this.threadName = name;
    }

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println(threadName + " - Count: " + i);
            try {
                Thread.sleep(500);
            } catch (InterruptedException e) {
                System.out.println(threadName + " interrupted");
            }
        }
        System.out.println(threadName + " finished");
    }
}

// Method 2: Implementing Runnable interface
class MyRunnable implements Runnable {
    private String taskName;

    MyRunnable(String name) {
        this.taskName = name;
    }

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println(taskName + " - Count: " + i);
            try {
                Thread.sleep(500);
            } catch (InterruptedException e) {
                System.out.println(taskName + " interrupted");
            }
        }
        System.out.println(taskName + " finished");
    }
}

public class ThreadRunnableDemo {
    public static void main(String[] args) {
        System.out.println("=== Using Thread class ===");

        // Using Thread class
        MyThread thread1 = new MyThread("Thread-1");
        MyThread thread2 = new MyThread("Thread-2");

        thread1.start();  // Creates new thread
        thread2.start();

        // Wait for threads to complete
        try {
            thread1.join();
            thread2.join();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        System.out.println("\n=== Using Runnable interface ===");

        // Using Runnable
        MyRunnable task1 = new MyRunnable("Task-1");
        MyRunnable task2 = new MyRunnable("Task-2");

        Thread t1 = new Thread(task1);
        Thread t2 = new Thread(task2);

        t1.start();
        t2.start();

        try {
            t1.join();
            t2.join();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        System.out.println("\n=== Using Lambda (Runnable) ===");

        // Using lambda expression (Java 8+)
        Thread lambdaThread = new Thread(() -> {
            for (int i = 1; i <= 3; i++) {
                System.out.println("Lambda thread: " + i);
            }
        });
        lambdaThread.start();

        System.out.println("Main thread ending");
    }
}
```

**Thread Class vs Runnable Interface:**

| Aspect               | Thread Class                | Runnable Interface        |
| -------------------- | --------------------------- | ------------------------- |
| Inheritance          | Extends Thread              | Implements Runnable       |
| Multiple inheritance | Cannot extend other class   | Can extend other class    |
| Object overhead      | Thread object for each task | Task object reusable      |
| Resource sharing     | Difficult                   | Easier                    |
| Thread pooling       | Not suitable                | More suitable             |
| Code separation      | Task in thread class        | Task separate from thread |

**Important Thread Methods:**

| Method             | Description                      |
| ------------------ | -------------------------------- |
| `start()`          | Starts thread execution          |
| `run()`            | Entry point for thread           |
| `sleep(long ms)`   | Pauses thread for specified time |
| `join()`           | Waits for thread to die          |
| `isAlive()`        | Checks if thread is running      |
| `getName()`        | Returns thread name              |
| `setName(String)`  | Sets thread name                 |
| `getPriority()`    | Returns thread priority          |
| `setPriority(int)` | Sets thread priority             |

**Advantages:**

_Thread Class:_

- Simple for basic threading
- Direct access to thread methods
- No need for additional Thread object

_Runnable Interface:_

- Allows extending other classes
- Promotes composition over inheritance
- Better for resource sharing
- Supports thread pooling
- More flexible design

**Disadvantages/Limitations:**

_Thread Class:_

- Cannot extend other classes
- Tight coupling of task and thread
- One task per thread object

_Runnable Interface:_

- Slightly more verbose
- Cannot access Thread methods directly

---

### 2.2 Creating a Thread

**Definition:**
Creating a thread in Java involves instantiating a thread object that encapsulates a task to be executed concurrently, either by extending the `Thread` class and overriding `run()` or by implementing the `Runnable` interface and passing it to a `Thread` constructor. The thread begins execution when `start()` is called.

**Core Concepts:**

- **Thread Object:** Represents thread of execution
- **run() Method:** Contains thread's task
- **start() Method:** Initiates thread execution
- **Thread States:** NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED

**Purpose & Justification:**

- Enables concurrent task execution
- Improves application responsiveness
- Utilizes multi-core processors
- Handles multiple operations simultaneously

**How It Works:**
When you create a Thread object, it's in NEW state. Calling `start()` transitions it to RUNNABLE, and the JVM scheduler allocates CPU time. The `run()` method executes, and upon completion, thread enters TERMINATED state.

**Practical Application:**

```java
// Method 1: Extending Thread class
class CounterThread extends Thread {
    private String name;

    public CounterThread(String name) {
        this.name = name;
    }

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println(name + ": " + i);
            try {
                Thread.sleep(300);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
}

// Method 2: Implementing Runnable
class PrinterTask implements Runnable {
    private String message;

    public PrinterTask(String message) {
        this.message = message;
    }

    @Override
    public void run() {
        for (int i = 0; i < 3; i++) {
            System.out.println(Thread.currentThread().getName() + ": " + message);
            try {
                Thread.sleep(400);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
}

public class CreateThreadDemo {
    public static void main(String[] args) {
        System.out.println("Main thread: " + Thread.currentThread().getName());

        // Method 1: Extending Thread
        CounterThread counter = new CounterThread("Counter");
        counter.start();  // Correct way - creates new thread
        // counter.run();  // Wrong! - runs in current thread

        // Method 2: Implementing Runnable
        Thread printer = new Thread(new PrinterTask("Hello"));
        printer.setName("PrinterThread");
        printer.start();

        // Method 3: Anonymous class
        Thread anonymous = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("Anonymous thread running");
            }
        });
        anonymous.start();

        // Method 4: Lambda expression (Java 8+)
        Thread lambda = new Thread(() -> {
            System.out.println("Lambda thread running");
        });
        lambda.start();

        // Method 5: Thread with name in constructor
        Thread namedThread = new Thread(() -> {
            System.out.println(Thread.currentThread().getName() + " running");
        }, "NamedThread");
        namedThread.start();

        // Checking thread states
        Thread stateDemo = new Thread(() -> {
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        });

        System.out.println("Before start: " + stateDemo.getState());  // NEW
        stateDemo.start();
        System.out.println("After start: " + stateDemo.getState());   // RUNNABLE

        try {
            stateDemo.join();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println("After join: " + stateDemo.getState());    // TERMINATED

        System.out.println("Main thread ending");
    }
}
```

**Thread States:**

| State         | Description                |
| ------------- | -------------------------- |
| NEW           | Created but not started    |
| RUNNABLE      | Ready to run or running    |
| BLOCKED       | Waiting for monitor lock   |
| WAITING       | Waiting indefinitely       |
| TIMED_WAITING | Waiting for specified time |
| TERMINATED    | Execution completed        |

**Advantages:**

- Multiple ways to create threads
- Flexible thread configuration
- Lambda support for concise code
- Full lifecycle control

**Disadvantages/Limitations:**

- Each thread consumes resources
- Requires careful synchronization
- start() can only be called once
- Thread creation overhead

---

### 2.3 Creating Multiple Threads

**Definition:**
Creating multiple threads in Java involves instantiating and starting several thread objects that execute concurrently, sharing CPU time through the JVM scheduler. Multiple threads enable parallel processing of tasks and improve overall program throughput on multi-core systems.

**Core Concepts:**

- **Concurrency:** Multiple threads executing simultaneously
- **Parallelism:** True simultaneous execution on multi-core CPUs
- **Thread Scheduling:** JVM/OS manages CPU allocation
- **Resource Sharing:** Threads share process memory

**Purpose & Justification:**

- Parallel processing of independent tasks
- Better CPU utilization
- Improved application responsiveness
- Handling multiple client requests

**How It Works:**
Multiple threads share the same process memory but have separate execution stacks. The JVM scheduler allocates CPU time slices to each thread. On multi-core systems, threads may execute truly in parallel on different cores.

**Practical Application:**

```java
class Worker extends Thread {
    private int workerId;
    private int taskCount;

    public Worker(int workerId, int taskCount) {
        this.workerId = workerId;
        this.taskCount = taskCount;
        setName("Worker-" + workerId);
    }

    @Override
    public void run() {
        System.out.println(getName() + " started");
        for (int i = 1; i <= taskCount; i++) {
            System.out.println(getName() + " - Task " + i);
            try {
                Thread.sleep(500);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
        System.out.println(getName() + " completed");
    }
}

class Calculator implements Runnable {
    private String operation;
    private int[] numbers;

    public Calculator(String operation, int[] numbers) {
        this.operation = operation;
        this.numbers = numbers;
    }

    @Override
    public void run() {
        int result = 0;
        switch (operation) {
            case "sum":
                for (int n : numbers) result += n;
                break;
            case "product":
                result = 1;
                for (int n : numbers) result *= n;
                break;
        }
        System.out.println(Thread.currentThread().getName() +
                           " (" + operation + "): " + result);
    }
}

public class MultipleThreadsDemo {
    public static void main(String[] args) {
        System.out.println("=== Multiple Worker Threads ===");

        // Create array of threads
        Worker[] workers = new Worker[3];
        for (int i = 0; i < workers.length; i++) {
            workers[i] = new Worker(i + 1, 3);
        }

        // Start all threads
        for (Worker worker : workers) {
            worker.start();
        }

        // Wait for all to complete
        for (Worker worker : workers) {
            try {
                worker.join();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }

        System.out.println("\n=== Calculator Threads ===");

        int[] numbers = {1, 2, 3, 4, 5};

        Thread sumThread = new Thread(new Calculator("sum", numbers), "SumThread");
        Thread productThread = new Thread(new Calculator("product", numbers), "ProductThread");

        sumThread.start();
        productThread.start();

        try {
            sumThread.join();
            productThread.join();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        System.out.println("\n=== Thread Array with Lambda ===");

        Thread[] threads = new Thread[5];
        for (int i = 0; i < threads.length; i++) {
            final int id = i + 1;
            threads[i] = new Thread(() -> {
                System.out.println("Thread " + id + " running on " +
                                   Thread.currentThread().getName());
            });
        }

        // Start all
        for (Thread t : threads) {
            t.start();
        }

        // Wait for all
        for (Thread t : threads) {
            try {
                t.join();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }

        System.out.println("\nAll threads completed. Main ending.");
    }
}
```

**Advantages:**

- Parallel task execution
- Better resource utilization
- Improved throughput
- Scalable on multi-core systems

**Disadvantages/Limitations:**

- Complex synchronization needed
- Potential race conditions
- Resource contention
- Debugging difficulty
- Thread overhead

---

### 2.4 Thread Priorities

**Definition:**
Thread priority in Java is an integer value (1-10) that hints to the JVM scheduler about the relative importance of threads for CPU time allocation. Higher priority threads may get more CPU time, though actual scheduling behavior depends on the underlying operating system.

**Core Concepts:**

- **Priority Range:** 1 (MIN_PRIORITY) to 10 (MAX_PRIORITY)
- **Default Priority:** 5 (NORM_PRIORITY)
- **Inherited Priority:** New thread gets creator's priority
- **Platform Dependent:** Actual effect varies by OS

**Purpose & Justification:**

- Influences thread scheduling
- Gives importance to critical threads
- Improves responsiveness of UI threads
- Guides resource allocation

**How It Works:**
Thread priority is a hint to the thread scheduler. Higher priority threads are generally preferred when multiple threads are runnable, but this is not guaranteed as scheduling is OS-dependent. Priority doesn't guarantee execution order.

**Practical Application:**

```java
class PriorityThread extends Thread {
    public PriorityThread(String name) {
        super(name);
    }

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println(getName() + " (Priority: " + getPriority() + ") - " + i);

            // Yield to other threads
            Thread.yield();
        }
    }
}

public class ThreadPriorityDemo {
    public static void main(String[] args) {
        System.out.println("Priority Constants:");
        System.out.println("MIN_PRIORITY: " + Thread.MIN_PRIORITY);   // 1
        System.out.println("NORM_PRIORITY: " + Thread.NORM_PRIORITY); // 5
        System.out.println("MAX_PRIORITY: " + Thread.MAX_PRIORITY);   // 10

        System.out.println("\nMain thread priority: " +
                          Thread.currentThread().getPriority());

        System.out.println("\n=== Creating threads with different priorities ===");

        PriorityThread low = new PriorityThread("LowPriority");
        PriorityThread normal = new PriorityThread("NormalPriority");
        PriorityThread high = new PriorityThread("HighPriority");

        // Set priorities
        low.setPriority(Thread.MIN_PRIORITY);      // 1
        normal.setPriority(Thread.NORM_PRIORITY);  // 5
        high.setPriority(Thread.MAX_PRIORITY);     // 10

        // Start threads (order doesn't guarantee execution order)
        low.start();
        normal.start();
        high.start();

        // Wait for completion
        try {
            low.join();
            normal.join();
            high.join();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        System.out.println("\n=== Priority Inheritance ===");

        Thread.currentThread().setPriority(8);

        Thread childThread = new Thread(() -> {
            System.out.println("Child thread priority: " +
                              Thread.currentThread().getPriority());
        });

        System.out.println("Parent priority set to: " +
                          Thread.currentThread().getPriority());

        childThread.start();

        try {
            childThread.join();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        System.out.println("\nDone!");
    }
}
```

**Thread Priority Constants:**

| Constant        | Value | Usage                            |
| --------------- | ----- | -------------------------------- |
| `MIN_PRIORITY`  | 1     | Background tasks, low importance |
| `NORM_PRIORITY` | 5     | Normal tasks (default)           |
| `MAX_PRIORITY`  | 10    | Critical tasks, high importance  |

**Advantages:**

- Influences scheduling decisions
- Can improve responsiveness
- Simple API to use
- Priority inheritance built-in

**Disadvantages/Limitations:**

- Platform-dependent behavior
- No guarantee of scheduling
- Can cause starvation if misused
- Not a replacement for proper design

---

### 2.5 Synchronization

**Definition:**
Synchronization in Java is a mechanism that controls access to shared resources by multiple threads using intrinsic locks (monitors) to ensure only one thread can execute a synchronized block or method at a time. It prevents race conditions and ensures thread safety by providing mutual exclusion.

**Core Concepts:**

- **Monitor Lock:** Object-level lock for synchronization
- **Critical Section:** Code that accesses shared resources
- **Mutual Exclusion:** Only one thread in synchronized section
- **synchronized Keyword:** Marks method or block for locking

**Purpose & Justification:**

- Prevents race conditions
- Ensures data consistency
- Provides thread safety
- Enables proper concurrent access

**How It Works:**
Every Java object has an intrinsic lock (monitor). When a thread enters a synchronized method/block, it acquires the lock. Other threads attempting to enter must wait until the lock is released. The JVM manages lock acquisition and release.

**Practical Application:**

```java
// Shared resource without synchronization (PROBLEMATIC)
class UnsafeCounter {
    private int count = 0;

    public void increment() {
        count++;  // NOT atomic: read, increment, write
    }

    public int getCount() {
        return count;
    }
}

// Thread-safe counter with synchronization
class SafeCounter {
    private int count = 0;

    // Synchronized method
    public synchronized void increment() {
        count++;
    }

    public synchronized int getCount() {
        return count;
    }
}

// Bank account example
class BankAccount {
    private double balance;

    public BankAccount(double initialBalance) {
        this.balance = initialBalance;
    }

    // Synchronized methods for thread safety
    public synchronized void deposit(double amount) {
        double newBalance = balance + amount;
        // Simulate processing time
        try { Thread.sleep(10); } catch (InterruptedException e) {}
        balance = newBalance;
        System.out.println(Thread.currentThread().getName() +
                           " deposited " + amount + ". Balance: " + balance);
    }

    public synchronized void withdraw(double amount) {
        if (balance >= amount) {
            double newBalance = balance - amount;
            try { Thread.sleep(10); } catch (InterruptedException e) {}
            balance = newBalance;
            System.out.println(Thread.currentThread().getName() +
                               " withdrew " + amount + ". Balance: " + balance);
        } else {
            System.out.println(Thread.currentThread().getName() +
                               " - Insufficient funds for " + amount);
        }
    }

    public synchronized double getBalance() {
        return balance;
    }
}

public class SynchronizationDemo {
    public static void main(String[] args) throws InterruptedException {
        System.out.println("=== Without Synchronization ===");

        UnsafeCounter unsafe = new UnsafeCounter();
        Thread[] unsafeThreads = new Thread[100];

        for (int i = 0; i < 100; i++) {
            unsafeThreads[i] = new Thread(() -> {
                for (int j = 0; j < 100; j++) {
                    unsafe.increment();
                }
            });
            unsafeThreads[i].start();
        }

        for (Thread t : unsafeThreads) {
            t.join();
        }
        System.out.println("Unsafe counter (expected 10000): " + unsafe.getCount());

        System.out.println("\n=== With Synchronization ===");

        SafeCounter safe = new SafeCounter();
        Thread[] safeThreads = new Thread[100];

        for (int i = 0; i < 100; i++) {
            safeThreads[i] = new Thread(() -> {
                for (int j = 0; j < 100; j++) {
                    safe.increment();
                }
            });
            safeThreads[i].start();
        }

        for (Thread t : safeThreads) {
            t.join();
        }
        System.out.println("Safe counter (expected 10000): " + safe.getCount());

        System.out.println("\n=== Bank Account Example ===");

        BankAccount account = new BankAccount(1000);

        Thread depositor = new Thread(() -> {
            for (int i = 0; i < 3; i++) {
                account.deposit(100);
            }
        }, "Depositor");

        Thread withdrawer = new Thread(() -> {
            for (int i = 0; i < 3; i++) {
                account.withdraw(150);
            }
        }, "Withdrawer");

        depositor.start();
        withdrawer.start();

        depositor.join();
        withdrawer.join();

        System.out.println("Final balance: " + account.getBalance());
    }
}
```

**Synchronization Types:**

| Type            | Syntax                              | Lock Used        |
| --------------- | ----------------------------------- | ---------------- |
| Instance method | `synchronized void method()`        | `this` object    |
| Static method   | `synchronized static void method()` | Class object     |
| Block (this)    | `synchronized(this) {}`             | `this` object    |
| Block (object)  | `synchronized(obj) {}`              | Specified object |
| Block (class)   | `synchronized(Class.class) {}`      | Class object     |

**Advantages:**

- Prevents race conditions
- Ensures data consistency
- Simple syntax
- Built into Java language

**Disadvantages/Limitations:**

- Performance overhead
- Can cause deadlocks
- Reduces concurrency
- Potential for contention

---

### 2.6 Using Synchronized Methods

**Definition:**
Synchronized methods in Java are methods declared with the `synchronized` keyword that automatically acquire the object's intrinsic lock before execution and release it upon completion. They ensure that only one thread can execute any synchronized method of an object at a time.

**Core Concepts:**

- **Instance Lock:** synchronized on `this` for instance methods
- **Class Lock:** synchronized on Class object for static methods
- **Automatic Lock Management:** JVM handles acquire/release
- **Reentrant:** Same thread can re-enter synchronized methods

**Purpose & Justification:**

- Simplifies thread-safe method implementation
- Automatic lock handling reduces errors
- Ensures atomic method execution
- Protects object state consistency

**How It Works:**
When a synchronized instance method is called, the thread attempts to acquire the lock on `this` object. If successful, it executes the method; otherwise, it waits. The lock is released when the method returns (normally or via exception).

**Practical Application:**

```java
class SharedResource {
    private int value = 0;
    private String status = "idle";

    // Synchronized instance method - locks on 'this'
    public synchronized void updateValue(int newValue) {
        System.out.println(Thread.currentThread().getName() +
                           " updating value from " + value + " to " + newValue);
        this.status = "updating";
        try { Thread.sleep(100); } catch (InterruptedException e) {}
        this.value = newValue;
        this.status = "idle";
        System.out.println(Thread.currentThread().getName() + " done updating");
    }

    // Another synchronized method - same lock
    public synchronized int getValue() {
        return value;
    }

    public synchronized String getStatus() {
        return status;
    }

    // Static synchronized method - locks on Class object
    private static int instanceCount = 0;

    public static synchronized void incrementInstances() {
        instanceCount++;
    }

    public static synchronized int getInstanceCount() {
        return instanceCount;
    }
}

class PrintService {
    // Synchronized method for thread-safe printing
    public synchronized void printDocument(String document) {
        System.out.println("\n[" + Thread.currentThread().getName() +
                           "] Printing: " + document);
        for (int i = 1; i <= 3; i++) {
            System.out.println("  Page " + i + " of " + document);
            try { Thread.sleep(200); } catch (InterruptedException e) {}
        }
        System.out.println("[" + Thread.currentThread().getName() +
                           "] Done printing: " + document);
    }
}

public class SynchronizedMethodDemo {
    public static void main(String[] args) throws InterruptedException {
        System.out.println("=== Synchronized Instance Methods ===");

        SharedResource resource = new SharedResource();

        Thread t1 = new Thread(() -> resource.updateValue(10), "Thread-1");
        Thread t2 = new Thread(() -> resource.updateValue(20), "Thread-2");

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println("Final value: " + resource.getValue());

        System.out.println("\n=== Static Synchronized Methods ===");

        Thread[] threads = new Thread[5];
        for (int i = 0; i < 5; i++) {
            threads[i] = new Thread(SharedResource::incrementInstances);
            threads[i].start();
        }

        for (Thread t : threads) {
            t.join();
        }

        System.out.println("Instance count: " + SharedResource.getInstanceCount());

        System.out.println("\n=== Print Service Example ===");

        PrintService printer = new PrintService();

        Thread user1 = new Thread(() -> printer.printDocument("Report.pdf"), "User-1");
        Thread user2 = new Thread(() -> printer.printDocument("Invoice.pdf"), "User-2");

        user1.start();
        user2.start();

        user1.join();
        user2.join();

        System.out.println("\nAll printing complete");
    }
}
```

**Instance vs Static Synchronized Methods:**

| Aspect      | Instance Method     | Static Method             |
| ----------- | ------------------- | ------------------------- |
| Lock object | `this` (instance)   | `ClassName.class`         |
| Scope       | Per object          | Per class                 |
| Can block   | Same object methods | Same class static methods |
| Usage       | Instance data       | Static/class data         |

**Advantages:**

- Clean, simple syntax
- Automatic lock management
- Exception-safe (lock released on exception)
- Reentrant by same thread

**Disadvantages/Limitations:**

- Locks entire method (may be excessive)
- Cannot lock specific portions
- One lock per object (potential bottleneck)
- Performance overhead

---

### 2.7 Thread Communication using `wait()`, `notify()`, and `notifyAll()`

**Definition:**
Thread communication methods `wait()`, `notify()`, and `notifyAll()` are methods of the `Object` class that enable threads to communicate about the state of shared resources by allowing threads to wait for conditions and notify waiting threads when conditions change. They must be called from within synchronized blocks while holding the object's monitor lock.

**Core Concepts:**

- **wait():** Releases lock and waits for notification
- **notify():** Wakes up one waiting thread
- **notifyAll():** Wakes up all waiting threads
- **Object Monitor:** Lock associated with every object

**Purpose & Justification:**

- Enables inter-thread communication
- Implements producer-consumer patterns
- Prevents busy waiting (spinning)
- Coordinates thread activities efficiently

**How It Works:**
When a thread calls `wait()`, it releases the object's lock and enters the wait set. When another thread calls `notify()` on the same object, one waiting thread is moved to the entry set. When `notifyAll()` is called, all waiting threads wake up and compete for the lock.

**Practical Application:**

```java
// Producer-Consumer Example
class SharedBuffer {
    private int data;
    private boolean hasData = false;

    // Producer puts data
    public synchronized void put(int value) {
        while (hasData) {
            try {
                System.out.println("Producer waiting...");
                wait();  // Wait until consumer takes data
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
        data = value;
        hasData = true;
        System.out.println("Produced: " + value);
        notify();  // Notify consumer
    }

    // Consumer gets data
    public synchronized int get() {
        while (!hasData) {
            try {
                System.out.println("Consumer waiting...");
                wait();  // Wait until producer puts data
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
        hasData = false;
        System.out.println("Consumed: " + data);
        notify();  // Notify producer
        return data;
    }
}

class Producer extends Thread {
    private SharedBuffer buffer;

    public Producer(SharedBuffer buffer) {
        this.buffer = buffer;
    }

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            buffer.put(i);
            try { Thread.sleep(500); } catch (InterruptedException e) {}
        }
    }
}

class Consumer extends Thread {
    private SharedBuffer buffer;

    public Consumer(SharedBuffer buffer) {
        this.buffer = buffer;
    }

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            buffer.get();
            try { Thread.sleep(800); } catch (InterruptedException e) {}
        }
    }
}

// notifyAll example - Multiple consumers
class MessageQueue {
    private String message = null;
    private boolean hasMessage = false;

    public synchronized void setMessage(String msg) {
        while (hasMessage) {
            try { wait(); } catch (InterruptedException e) {}
        }
        message = msg;
        hasMessage = true;
        System.out.println("Message set: " + msg);
        notifyAll();  // Wake all waiting consumers
    }

    public synchronized String getMessage() {
        while (!hasMessage) {
            try { wait(); } catch (InterruptedException e) {}
        }
        hasMessage = false;
        String msg = message;
        System.out.println(Thread.currentThread().getName() + " got: " + msg);
        notifyAll();
        return msg;
    }
}

public class ThreadCommunicationDemo {
    public static void main(String[] args) throws InterruptedException {
        System.out.println("=== Producer-Consumer Pattern ===\n");

        SharedBuffer buffer = new SharedBuffer();
        Producer producer = new Producer(buffer);
        Consumer consumer = new Consumer(buffer);

        producer.start();
        consumer.start();

        producer.join();
        consumer.join();

        System.out.println("\n=== Multiple Consumers with notifyAll ===\n");

        MessageQueue queue = new MessageQueue();

        // Multiple consumers
        Thread c1 = new Thread(() -> queue.getMessage(), "Consumer-1");
        Thread c2 = new Thread(() -> queue.getMessage(), "Consumer-2");

        c1.start();
        c2.start();

        Thread.sleep(500);  // Let consumers wait

        // Producer sends messages
        new Thread(() -> {
            queue.setMessage("Hello");
            try { Thread.sleep(100); } catch (InterruptedException e) {}
            queue.setMessage("World");
        }).start();

        c1.join();
        c2.join();

        System.out.println("\nThread communication complete");
    }
}
```

**wait(), notify(), notifyAll() Comparison:**

| Method          | Action             | Threads Affected             | Usage              |
| --------------- | ------------------ | ---------------------------- | ------------------ |
| `wait()`        | Release lock, wait | Calling thread               | Wait for condition |
| `wait(long ms)` | Wait with timeout  | Calling thread               | Timed wait         |
| `notify()`      | Wake one thread    | One arbitrary waiting thread | Single consumer    |
| `notifyAll()`   | Wake all threads   | All waiting threads          | Multiple consumers |

**Important Rules:**

| Rule                | Description                               |
| ------------------- | ----------------------------------------- |
| Must hold lock      | Must be in synchronized block/method      |
| Always use loop     | Use `while`, not `if`, for wait condition |
| IllegalMonitorState | Thrown if lock not held                   |
| Spurious wakeups    | Thread may wake without notify            |

**Advantages:**

- Efficient thread coordination
- No busy waiting
- Built into Object class
- Simple API

**Disadvantages/Limitations:**

- Must hold lock before calling
- notify() is unpredictable
- Potential for missed signals
- Complex debugging

---

### 2.8 Suspending, Resuming, and Stopping Threads

**Definition:**
Suspending, resuming, and stopping threads refers to controlling thread execution lifecycle, where suspension temporarily pauses a thread, resuming continues a paused thread, and stopping terminates a thread's execution. The original methods (`suspend()`, `resume()`, `stop()`) are deprecated due to safety issues, and modern Java uses flags and interruption.

**Core Concepts:**

- **Deprecated Methods:** `suspend()`, `resume()`, `stop()` are unsafe
- **Volatile Flag:** Use boolean flag for thread control
- **Interrupt:** `interrupt()` method for cooperative stopping
- **Thread Safety:** Proper control without deadlocks

**Purpose & Justification:**

- Controls thread execution dynamically
- Allows graceful thread termination
- Enables pause/resume functionality
- Prevents resource leaks and deadlocks

**How It Works:**
Instead of using deprecated methods, threads should check a volatile flag or interrupt status to determine if they should pause or stop. The `interrupt()` method sets an interrupt flag and wakes sleeping threads. Threads must cooperatively respond to these signals.

**Why Deprecated Methods Are Unsafe:**

| Method      | Problem                                          |
| ----------- | ------------------------------------------------ |
| `stop()`    | Abruptly terminates, leaves objects inconsistent |
| `suspend()` | Holds locks while suspended, causes deadlock     |
| `resume()`  | Depends on suspend(), shares its problems        |

**Practical Application:**

```java
// Modern approach using volatile flags and interrupt
class ControllableThread extends Thread {
    private volatile boolean suspended = false;
    private volatile boolean stopped = false;

    public void run() {
        System.out.println(getName() + " started");

        int counter = 0;
        while (!stopped) {
            // Check for suspension
            synchronized (this) {
                while (suspended && !stopped) {
                    try {
                        System.out.println(getName() + " suspended");
                        wait();
                    } catch (InterruptedException e) {
                        System.out.println(getName() + " interrupted while suspended");
                        Thread.currentThread().interrupt();
                    }
                }
            }

            if (stopped) break;

            // Do work
            counter++;
            System.out.println(getName() + " working... count: " + counter);

            try {
                Thread.sleep(500);
            } catch (InterruptedException e) {
                System.out.println(getName() + " interrupted during sleep");
                if (stopped) break;
            }
        }

        System.out.println(getName() + " stopped. Final count: " + counter);
    }

    // Suspend thread
    public synchronized void suspendThread() {
        suspended = true;
        System.out.println("Suspend requested for " + getName());
    }

    // Resume thread
    public synchronized void resumeThread() {
        suspended = false;
        notify();
        System.out.println("Resume requested for " + getName());
    }

    // Stop thread gracefully
    public synchronized void stopThread() {
        stopped = true;
        suspended = false;  // In case it's suspended
        notify();           // Wake up if waiting
        interrupt();        // Interrupt if sleeping
        System.out.println("Stop requested for " + getName());
    }
}

// Using interrupt for stopping
class InterruptibleTask implements Runnable {
    @Override
    public void run() {
        System.out.println("Task started");

        try {
            while (!Thread.currentThread().isInterrupted()) {
                System.out.println("Working...");
                Thread.sleep(500);
            }
        } catch (InterruptedException e) {
            System.out.println("Task interrupted during sleep");
            // Restore interrupted status if needed
            Thread.currentThread().interrupt();
        }

        System.out.println("Task ended. Interrupted: " +
                          Thread.currentThread().isInterrupted());
    }
}

public class ThreadControlDemo {
    public static void main(String[] args) throws InterruptedException {
        System.out.println("=== Controllable Thread Demo ===\n");

        ControllableThread thread = new ControllableThread();
        thread.setName("Worker");
        thread.start();

        Thread.sleep(2000);  // Let it run

        thread.suspendThread();
        Thread.sleep(2000);  // Stay suspended

        thread.resumeThread();
        Thread.sleep(2000);  // Run again

        thread.stopThread();
        thread.join();

        System.out.println("\n=== Interrupt Demo ===\n");

        Thread task = new Thread(new InterruptibleTask());
        task.start();

        Thread.sleep(2000);  // Let it run

        task.interrupt();  // Request stop
        task.join();

        System.out.println("\nDemo complete");
    }
}
```

**Modern Thread Control Methods:**

| Goal           | Modern Approach             |
| -------------- | --------------------------- |
| Stop thread    | volatile flag + interrupt() |
| Suspend thread | volatile flag + wait()      |
| Resume thread  | notify() + flag reset       |
| Check status   | isInterrupted()             |

**Best Practices:**

| Practice          | Description                         |
| ----------------- | ----------------------------------- |
| Use volatile      | For flags visible across threads    |
| Check regularly   | Check stop flag in loop             |
| Handle interrupts | Catch InterruptedException properly |
| Clean up          | Release resources before stopping   |
| Use finally       | Ensure cleanup code runs            |

**Advantages:**

- Safe thread control
- No deadlock risk
- Cooperative termination
- Clean resource release

**Disadvantages/Limitations:**

- More code than deprecated methods
- Requires thread cooperation
- Must handle interrupts properly
- Complex state management

---

# Quick Reference Tables

## Exception Handling Summary

| Keyword | Purpose                        |
| ------- | ------------------------------ |
| try     | Encloses risky code            |
| catch   | Handles exception              |
| finally | Cleanup code (always runs)     |
| throw   | Throws an exception            |
| throws  | Declares exception possibility |

## Thread Methods Summary

| Method      | Purpose                             |
| ----------- | ----------------------------------- |
| start()     | Begin thread execution              |
| run()       | Thread's task (don't call directly) |
| sleep(ms)   | Pause current thread                |
| join()      | Wait for thread to finish           |
| interrupt() | Request thread interruption         |
| yield()     | Hint to give up CPU                 |
| wait()      | Release lock and wait               |
| notify()    | Wake one waiting thread             |
| notifyAll() | Wake all waiting threads            |

---

_End of Study Guide - CIE-II Java (OOPs)_
