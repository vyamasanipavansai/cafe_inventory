# Campus Cafe Inventory

## 1. Warmup.java
I predicted:
7 5.0 -126
Two
Three

Actual output:
7 5.0 -126
Two
Three

(int) 7.9 cuts off the decimal part, giving 7 (no rounding). Assigning an int
to a double gives 5.0. 130 does not fit in a byte (range -128 to 127), so it
wraps around to -126. The switch has no break statements, so after matching
case 2 it falls through and also runs case 3.

## 2. static vs instance variable
totalProducts is static: one copy belongs to the class and is shared by all
Product objects, so it counts how many were created. name is an instance
variable: every object has its own copy.

## 3. Copy constructor
It creates a new Product and copies name, price and quantity from an existing
one, and increases totalProducts. The new object is separate in memory, so
changing p2.name only changes p2's own field and p1.name stays the same.

## 4. Casting (int) average
Converting double to int can lose information (the decimal part), so Java
requires an explicit cast to show you accept that. The decimal part is
discarded, not rounded, so 12.75 becomes 12.