

-----------------
The C# coding conventions are translated from [Id's Code Style](https://fabiensanglard.net/fd_proxy/doom3/CodeStyleConventions.pdf).

## General
### Tabs
Use real tabs that equal 4 spaces. Make sure that your IDE is set to insert 4 spaces for a tab. 

## Parentheses
Pad parenthesised expressions with spaces to make it easier to read.
```csharp
if ( x ) {
}
```
instead of 
```csharp
if(x){
}
```

and

```sharp
x = ( y * 0.5f );
```
instead of
```csharp
x = (y * 0.5f);
```
### if, else and else if
Opening bracket starts on the same line as the **if**
```csharp
if ( x ) {
}
```
**else** starts in the same line as the last closing brace.
```csharp
if ( x ) {
} else {
}
```

### Precision
Use precision specification for floating point values unless there is an explicit need for a double.
```csharp
float f = 0.5f;
```
Instead of
```csharp
float f = 0.5;
```
and
```csharp
float f = 1.0f;
```
instead of
```csharp
float f = 1.f;
```

### Functions
Function names start with an upper case
```csharp
void Function( void );
```
In multi-word function names, each word starts with an upper case (camelback)
```csharp
void ThisFunctionDoesSomething( void );
```
### Variables
Variable names start with a lower case character.
```csharp
float x;
```
Variables also adhere to camelback casing
```csharp
float angularVelocity;
```

### Classes
The standard class header for a class is:
```csharp
/*
================================================================================
Description
================================================================================
*/
```
The header spans across 80 character spaces.
All class names start with a capital letter and adhere to camelback styling.
```csharp
class RobotController{
    private float x;
    public float MotorRPM { get; set; }
}
```
Private variables adhere to the same naming conventions as variables. Public variables start with a capital but must incorporate automated public getter and setter. 

Ordering of class variables and methods should be as follows:
1. List of friend classes
2. Public variables
3. Public methods
4. Protected variables
5. Protected methods
6. Private variables
7. Private methods

This allows the public interfaces to be easily found at the beginning of the class. 