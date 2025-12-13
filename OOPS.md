# OOPS 
### Introduction to classes and objects
OOP is a programming paradigm that organizes code into objects which represent real-world entities. It allows developers to model complex systems by breaking them down into smaller manageable pieces

**Ex**: Imagine a car manufacturing company. To produce cars the company uses a design blueprint
The blueprint defines the structure and functionality of a car (e.g.,the number of wheels, type of engine, color, etc.)

**Class**
A class is a blueprint for creating objects. It defines the properties(attributes) and behaviours (methods) that the object will have. 

**Key Characteristics of a class**
1. **Attributes(State):** These are variables defined within the class that describe the characteristics of the object
2. **Methods(Behaviour):** These are functions defined in the class that describes what the objects can do.
3. **Constructor:** A special method used to initialize the attributes of the class when an object is created.
```
public class Car{
    // Attributes
    String manufacturer;
    String model;
    int year;
    
    // Constructor
    public Car(String manufacturer, String model, int year){
        this.manufacturer = manufacturer;
        this.model = model;
        this.year = year;
    }
    
    // Methods:
    public void startEngine(){
        System.out.println("Start the engine");
    }
}
```

**Object**

An object is an instance of a class. It represents a specific realization of the class blueprint, with its own unique sets of data, In the car analogy, each manufactured car is an object and it holds specific values for its attributes (e.g. make: "Toyota", model: "Corolla", year: 2021)

**Key Characteristics of an Object**
1. **State**: Represented by the object's attribute
2. **Behaviour**: Defined by the methods the object can execute 
3. **Identity**: A unique reference to the object in memory

```
public class Main {
    public static void main(Stringl] args){
    // Creating objects
    Car car1 = new Car ("Toyota", "Corolla", 2021);
    Car car2 = new Car ("Honda", "Civic", 2022);

    // Using objects
    car1.startEngine(); // Output: The 2021 Toyota Corolla's engine has started.
    car2. startEngine(); // Output: The 2022 Honda Civic's engine has started.

    car1. displayInfoO; // Output: Car Info: Toyota Corolla (2021)
    car2.displayInfo(); // Output: Car Info: Honda Civic (2022)
    }
}
```

**Conclusion:** A class provides the structure and design, while object that structure to life within specific data. Together, they enable the creation of modular, reusable and scalable applications. By practicing these concepts you lay a strong foundation for tackling more advanced topics in OOP.

### Constructor & its types

**Constructor**
**Types of constructor**
1. **Default Constructor:**
2. 
### this keyword
### Polymorphism & It's types
### Encapsulation
### Abstraction
### Access Modifiers
### Class Relationship Diagrams (different kinds of arrows in class diagrams)
### Generics && Wildcards