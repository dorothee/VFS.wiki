
### Objective
Learn using java basic concepts to declare classes, constructors, refer to its fields and use constants.

### Tasks
* Create a java project called `CirclesIntersection`
* Create a class called `Point` with the following fields:
     - `x`
     - `y`
* Create a class called `Circle` with the following fields:
     - `Point center`
     - `radii`

* Add the following methods to class `Circle`:
      - `getArea()`
      - `getLength()`
* Create a class called `Intersection` with the method `solve` that
     - receives 2 objects of type `Circle`
     - returns a `Point`
* In the method `solve` implement the intersection of circles [1], [2]
* Declare a constant (as `static final` field) for `pi` instead of `Math.pi`.
* Create a class with the main method and test the functionality of the previous points.

### Bonus
* In the `Circle` class, override the `toString()` method to print `(x, y; length)`
    - for example, `Circle myCircle = new Circle(new Point(0, 1), 0.7)` 
       - where `(0, 1)` is the center of the circle and `0.7` is its radius
    - `myCircle.toString()` should output: `(0, 1; 43.9822)`
* In the main class create a collection of circle objects using java collections [6]
    - sort the collection by their length using a `Comparator` [7] 
    - print the sorted collection using the `toString()` method of `Circle`

***
### Diary (filled by the student)
I started developing my code about Cycles, but I´ve broke somehow my computer and lost all the data. It is not working now, so week 2 deleyed to week 3 unfortunately, because I have to use computers at university until I will find anybody who could recover my hardware. Finaly I have done that part, learning about packages, classes, set() and get() functions, constructors. Moreover I reminded formulas for cicles intersection and used new library Math.

***

### Resources
1. http://mathworld.wolfram.com/Circle-CircleIntersection.html
2. http://math.stackexchange.com/questions/256100/how-can-i-find-the-points-at-which-two-circles-intersect
4. http://en.wikipedia.org/wiki/Circle
5. http://www.javabeginner.com/learn-java/java-constructors
6. http://www.vogella.com/tutorials/JavaCollections/article.html
7. http://tutorials.jenkov.com/java-collections/sorting.html


