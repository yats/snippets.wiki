# Optionals 

Introduced in java 1.8 , optionals helps you avoid nullPointeurException; Not only that, it also gives useful methods to manage the returning values while exploiting functional programming. 

> Useful resources : 
[Youtube tutorial](https://www.youtube.com/watch?v=1xCxoOuDZuU)

How to create an optional 
```java
Optional<String> opt = Optional.ofNullable(name); // If the object can be null.`
Optional<String> opt = Optional.of(name); // If you are sure the object can't be null. `
```

This can help you avoid nullPointeurException if, for example, you return an Optional in your getters. Not only that, you can make use of all the functions avaible the filter, reduce, map the returning value 

```java
public boolean priceIsInRange2(Modem modem2) {
     return Optional.ofNullable(modem2)
       .map(Modem::getPrice)
       .filter(p -> p >= 10)
       .filter(p -> p <= 15)
       .isPresent();
 }

// Instead of 

public boolean priceIsInRange1(Modem modem) {
    boolean isInRange = false;
 
    if (modem != null && modem.getPrice() != null 
      && (modem.getPrice() >= 10 
        && modem.getPrice() <= 15)) {
 
        isInRange = true;
    }
    return isInRange;
}
```

# Java streams 

> Useful tutorial : [Youtube Tutorial] (https://www.youtube.com/watch?v=t1-YZ6bF-g0)

The link above explains a lot. All the source code used is in the link below (The part with paths, and the one with statistics are very interesting) : 

https://github.com/joeyajames/Java/blob/master/Java%208%20Streams/JavaStreams.java

# Lambda expressions and function reference

Lambda expressions introduce functional programming to Java
It introduced the possibility to define a standalone function objects that can be assigned to a variable or a value 

```
aBlockOfCode = public void method() {
  System.out.println("New output");
}
```

A lot of things can be ommitted here : the public, and the name and the name of the method. 
The people of Java went even a step further and removed the return method; The java compiler is now smart enough to know the return type when using lambda expressions. 
The code above becomes 

```
aBlockOfCode () -> {
  System.out.println("New output");
}
```



