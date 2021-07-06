The `point` data structure is used to store two floats as an `x, y` coordinate pair.

## Constructors
`Point()`
```java
Point ScreenCoord = new Point();
```
Results in a `Vector4` with the value of `0, 0`

---

`Vector4(float x, float y)`
```java
Point ScreenCoord = new Point(400, 600);
```
Results in a `Point` with the value of `400, 600`

## Methods
`setX(float x)`
```java
ScreenCoord.setX(53);
```
Sets the value of `x` to 53

---

`setY(float y)`
```java
ScreenCoord.setY(326);
```
Sets the value of `y` to 326

---

`getX()`
```java
ScreenCoord.getX();
```
Returns the value of `x` 

---

`getY()`
```java
ScreenCoord.getY();
```
Returns the value of `y`
