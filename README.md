# Someas

## Fixing `Could not find or load main class CompileTime.animalDemo`

From your screenshot, the error happens because Java is trying to run a class named `CompileTime.animalDemo`, but that class does not exist as a compiled class with a valid `main` method.

### 1) Put your files in the correct package folder
If your file starts with:

```java
package CompileTime;
```

then the file should live in a `CompileTime/` folder, and all related classes should use the same package declaration.

### 2) Create a main class that Java can run
Java needs a class with:

```java
public static void main(String[] args)
```

Example (`CompileTime/animalDemo.java`):

```java
package CompileTime;

class Animal {
    void sound() {
        System.out.println("Animal makes sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

public class animalDemo {
    public static void main(String[] args) {
        Animal a = new Animal();
        Animal d = new Dog();

        a.sound();
        d.sound();
    }
}
```

### 3) Compile and run from the project root

```bash
javac CompileTime/animalDemo.java
java CompileTime.animalDemo
```

### 4) VS Code tip
Use **Run Java** on the class that contains `main`, not on `animal.java` if it has no `main` method.
