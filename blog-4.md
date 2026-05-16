4. How do the four pillars of OOP—Inheritance, Polymorphism, Abstraction, and Encapsulation—help manage logic and reduce complexity in large-scale TypeScript projects?

# OOP has four main pillars—Inheritance, Polymorphism, Abstraction, and Encapsulation. These concepts help to make software development easier, reusable, and less complex in large applications.

## Inheritance:
.Inheritance is the method to create a hierarchy between classes by inheriting from other classes.

.A class whose properties are inherited is known as parent class or super class or base class.
A class that inherits the properties of parent class is known as child class.
Inheritance is a relationship between two or more classes where derived class inherits properties of base class.

## Example:
class Add {
    int a = 22;
    int b = 33;

    void add() {
        int c = a + b;
        System.out.println(c);
    }
}

class Calc extends Add {
    void display() {
        System.out.println("Hello from child");
    }
}

public class Main {
    public static void main(String[] args) {
        Calc c1 = new Calc();
        c1.add();
        c1.display();
    }
}


## Polymorphism:
.Polymorphism means “many forms”. It allows the same method to behave differently based on object or input.
.It can be achieved using method overloading and method overriding.
.It increases flexibility in code.

## Examples:
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    void sound() {
        System.out.println("Bark");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        a.sound();
    }
}

## Abstraction:
Abstraction is the process of hiding implementation details and showing only functionality.
.It reduces complexity.
.It is achieved using abstract classes and interfaces.

## Example:
abstract class Payment {
    abstract void pay();
}

class Bkash extends Payment {
    void pay() {
        System.out.println("Payment using Bkash");
    }
}

public class Main {
    public static void main(String[] args) {
        Payment p = new Bkash();
        p.pay();
    }
}

## Encapsulation:
Encapsulation is the process of wrapping data and methods into a single unit (class) and restricting direct access to data.
.It is used to protect data using private variables and public methods.
.It improves security and control.

## Access modifier:
1. private:Only accessable from class.
2. Public:Anywhere within the package.
3. Default: Anywhere within the package but not outside the package.
4. Protected: Anywhere within the package and the package through child.

## Example:
class Student {
    private int id;

    public void setId(int id) {
        this.id = id;
    }

    public int getId() {
        return id;
    }
}

public class Main {
    public static void main(String[] args) {
        Student s = new Student();
        s.setId(101);
        System.out.println(s.getId());
    }
}