[Replit Code Link](https://replit.com/@DylanRoman/FRQs#Main.java)

# How to run the FRQ's
- We have a menu that lets the user select which FRQ they want to run. When the user enters a specific number given, that Frq will run.

## FRQ2 Using Objects
- Create a Method (Class Function)
```
public void display() {
 System.out.println(sequence); //prints sequence
}
```
- Initialize Class (Create an object from a class)
```
LightSequence GradShow = new LightSequence("0101 0101 0101");
```
- Call object method
```
String resultSeq = GradShow.insertSegment("1111 1111", 4);
```

## FRQ3 Boolean Expressions and if Statements
- If statement requires condition to be in parenthesis (differs from python where it doesn't)
- Only runs if condition is fulfilled
```
if (this.rsvp == true) {
 ...
}
```
- Elif from python is else if in java
- Only runs if condition is fulfilled and previous if statements are not fulfilled
```
else if (this.selection == 2) {
 ...
}
```
- Else is identical to python, with brackets instead of a colon
```
else {
- Runs if all if or else if statements are not fulfilled
 ...
}
```

## FRQ4 Iteration
- While loop (Repeats until a condition is met)
- Condition contains a compound boolean statement
```
while (round <= maxRounds && p1coins >= 3 && p2coins >= 3) {
 ...
}
```


## FRQ5 Writing Classes
- Getter allows private variables to be called
- Without getter variable would not be accessible outside of the class
```
public String getHostName(){
 return hostName;
}
```
- Setter mutates class variable
```
public void setAddress(String address)
{
 this.address = address;
}
```
- void methods do not accept a return
- classes with other method types require a return, and return a value
```
public void invite(String guest)
{
 System.out.println("Dear "+ this.hostName +", please attend my event at "+ this.address +". See you then, "+ guest + ".");
}
```
## FRQ6 Array
- Arrays have set lengths
- Arraylists do not have set lengths (more similar to a python list)
```
ArrayList<String> list = new ArrayList<String>();

list.add(userWord);
list.add(userWord2);
```

## FRQ7 ArrayList
- Arraylists are objects
- List is not
```
import java.util.ArrayList;
```
- Since arraylists are objects, they have methods
- Lists do not use methods
- Ex: Adding to an arraylist requires a method
```
ArrayList<String> possibleNames = new ArrayList<String>();
possibleNames.add("test");
```

## FRQ8 2D Array
- 2d Array notation for calling a value: 2dAray[x][y]
```
plot = farmPlots[i][j];
```
- Declare compound boolean variable
```
private frq8[][] farmPlots;
```

## FRQ9 Inheritance
- Subclass (child) extends main (parent) class
```
public class frq9_sub extends frq9 {
 ...
}
```
- Super allows subclass to refer to parent class (variables, methods, etc)
```
super(title, author);
```
- Subclass inherits attributes from main class
```
public class frq9_sub extends frq9 {
    private String illustrator;

    public frq9_sub(String title, String author, String illustrator) {
        super(title, author);
        this.illustrator = illustrator;
    }
```

## FRQ10 Recursion
- Recursive function calls itself until condition is met
```
public static int gcf(int x, int y){

        int temp = x % y;
        if(temp == 0){
            return y;
        }
        else{
            return gcf(y, temp);
        }
    }

```
- Condition is called a "base case"
```
int temp = x % y;
if(temp == 0){
 return y;
}
```
