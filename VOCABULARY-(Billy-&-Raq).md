### Competency means some or all of the following
*******************
1. Wikis, [Jekyll](https://chiefguap.github.io/p1-DataPirates/), or other illustrations showing experience
1. [Running code from within your project](https://movietalk.nighthawkcodingsociety.com)
1. Correct vocabulary used in explanations


### List of tech terms required to show FRQ year-to-date competency
*******************
* Casting, specifically for Division
* // setting num1 and num2 to 10 and 5. 
* //double makes num1 and num2 a double so when we divide it can return a more specific number (decimal)
```
    int num1 = 10;
    int num2 = 5;

    double dub1 = (double)num1;
    double dub2 = (double)num2;

    System.out.println(dub1 / dub2);
```
* Casting, specifically for Truncating or Rounding
* // changing dub1 from a double to an integer, it truncates the decimal.
```
    double dub1 = 9.999;
    int int1 = (int)dub1;
```
* Wrapper Classes, why wrap int, double
* // this specifies the variable type. in this situation it is specifying an integer
```
    ArrayList<Integer> factor1 = factor(this.num1);
```
* Concatenation, rules on mixed type Concatenation
* // This method acts on the first string and then takes the string to combine as a parameter:
```
String myString = " I have decided to stick with love.;
myString = myString.concat(" Hate is too great a burden to bear.");
System.out.println(myString);
```
* Math class, specifically Random usage
* // Math is an import
* // we use the random function from math package
```
    double random = Math.random();
import java.lang.Math; //importing Math class in Java
class MyClass {
  int randomWithRange(int min, int max){   //defining method for a random number generator

    int range = (max - min) + 1;     
    return (int)(Math.random() * range) + min;
  }  
  public static void main( String args[] ) {
    MyClass obj1=new MyClass();       // creating an object of MyClass
    int rand=obj1.randomWithRange(1,100); // range is from 1 to 100 
    System.out.println(rand);
  }
}
```
* Compound Boolean Expression
* // using and requires both booleans to be true/false
* // using or requires at least 1 to be true/false

```
public class TestNum
{
   public static void main(String[] args)
   {
     int score = 10; 
     if (score < 0 || score > 100)
     {
         System.out.println("Score has an illegal value.");
     }
     if (score >= 0 && score <= 100)
     {
         System.out.println("Score is in the range 0-100");
     }

   }
}
```

* Truth Tables
![truth tables](https://github.com/ChiefGuap/p1-DataPirates/blob/master/src/main/resources/static/images/truth%20tables.png)
* De Morgan's Law
* // They show how to handle the negation of a complex conditional, which is a conditional statement with more than one condition joined by an and (&&) or or (||), such as (x < 3) && (y > 2).
```
public class Test1

{
   public static void main(String[] args)
   {
     int x = 2;
     int y = 3;
     if (!(x < 3 || y > 2)) System.out.println("first case");
     else System.out.println("second case");
   }
}
```
* Comparing Numbers
* //an if condition statemant 
* // we use the a==b parameter because a=b would set a=b and not compare them
```
public class SimpleTesting{ 
    public static void main(String[] args) {
        int a = 19;
        int b = 18;
        if(a==b) {
            System.out.println("Both are equal");
        }else System.out.println("Not equal");
    }
}
```
* Comparing Strings
* // . equals allows us to compare strings like == does with numbers
```
class Teststringcomparison{  
 public static void main(String args[]){  
   String s1="techtalking";  
   String s2="TECHTALKING";  
  
   System.out.println(s1.equals(s2));//false  
   System.out.println(s1.equalsIgnoreCase(s2));//true  
 }  
}  
```
* Comparing Objects
* // we created a new double and long variable
* // we use the equals method to compare the numbers
* // since x and y are both different numbers, it  will compare what the first print statement
```
public class ObjectComparisonExample  
{  
public static void main(String[] args)   
{  
* //creating constructor of the Double class   
Double x = new Double(123.45555);  
* //creating constructor of the Long class   
Long y = new Long(9887544);  
* //invoking the equals() method   
System.out.println("Objects are not equal, hence it returns " + x.equals(y));  
System.out.println("Objects are equal, hence it returns " + x.equals(123.45555));  
}  
}  
```
* for loop, enhanced for loop
* // enhanced for loop makes it easier in java to iterate over a list (enhanced for loop is more similar to the for loop in python)
```
    for (int i = 0; i < array.length; i++) {
        System.out.println(array[i]);

    for (int value : array) {
        System.out.println(array);
}
```
* while loop versus do while loop
* //do while loops always iterates at least once, while a while loop does not 
```
   while (count < 11) {
        System.out.println("Count is: " + count);
        count++;
    }
    do {
        System.out.println("Count is: " + count);
        count++;
    } while (count < 10);
```
* nested loops
* //a nested loop is a loop within a loop
```
int weeks = 3;
    int days = 7;

    // outer loop prints weeks
    for (int i = 1; i <= weeks; ++i) {
      System.out.println("Week: " + i);

      // inner loop prints days
      for (int j = 1; j <= days; ++j) {
        System.out.println("  Day: " + j);
      }
```
* Big O notation (Hash map, Binary Search, Single loop, Nested Loop)
* //Big O notation is how many times a loop will iterate, the big o in this situation is n because it iterates n times
```
    for (int i=0 ;i<n; i++){
    - big o = n
```
* Creating a Class, describe Naming Conventions
* //we define our variables then create a constructor to create a class
```
public class method_for gcf{

    //variables
    private int x;
    private int num1;
    private int num2;
    private int gcf;

    //constructor
    public method_for(int num1, int num2) {
        this.num1 = num1;
        this.num2 = num2;
        this.gcf = gcf;
    }
```
* Constructor, describe why there is no return
* //Constructor lets us initialize the class, there is no return because it initializes and is not a method
```
//constructor
public method_for(int num1, int num2) {
    this.num1 = num1;
    this.num2 = num2;
    this.gcf = gcf;
}
```
* Accessor methods, relationship to getter
* //returns a private variable
```
@Getter does the accessor methods automatically

    public String getMake(){
        return make;
    }
```
* Mutator methods, relationship to setter, describe void return type
* //changes a class variable there is no void because it does not return a value, instead it mutates the class
```
   @Setter does mutator method automatically

    public void setId(long id){
        id = this.id;
    }
```
* Static variables, Class variables
* //Class variables: variables used in the class
```
    private String article_name;
    private int rating;
    private int review_total;
```
* //Static variables: variables that are not exclusive to a class
```
    static String article_name;
    static int rating;
    static int review_total
```
* Static methods, Class methods
*//Static method is a function that does not need to have an object created in a class
```
public static void avg avg(){
        //create sum variable
        double valsum = 0;
        //sum of array
        for (int x = 0; x<this.values.length; x++){
            valsum += this.values[x];
        }
        double valavg = valsum/this.values.length;
        return valavg;
    }
}
```
* //Class method is a function within a class, it gives a class functionality
```
public static void avg avg(double values){
        //create sum variable
        double valsum = 0;
        //sum of array
        for (int x = 0; x<values.length; x++){
            valsum += values[x];
        }
        double valavg = valsum/values.length;
        System.out.println(valavg.toString());
    }
}
```
* this Keyword
* //this.values uses the values variable from the constructor, not the method
```
        this.values = values;
```
* main method, tester methods
* //a class cannot be run by it self, a static void main is neccesary to create an object from a class and test it.
```
    public static void main(String[] args){
        System.out.println("Hello World!");
    }
```
* Inheritance, extends
* //Subclasses (child) inherit attributes from the parent class, if the parent class had a method called "function" the sublcass will also have an identical method witht the same name
```
public class method_for extends gcf{
```
* Subclass constructor, super Keyword
* //subclasses use super to inherit variables from the parent class instead of a traditional constructor
```
    super(int num1, int num2);
```
* Overloading a method, same name different parameters
```
* //allows a funciton to be used with different data types
    public int multiply(int x, int y){
        return x * y;
    }

        public int multiply(double x, double y, z){
        return x * y * z;
    }
```
* Overriding a method, same signature of a method
* //Allows a subclass (child) to change the function of a method from the parent class
```
    @Override
    //a recursive function runs itself until its base case is reached
    public int findgcf() {
        //base case
        if (this.num1 % check == 0 && this.num2 % check == 0) {
            return check;
        }

        //run function
        this.check --;
        return findgcf();
    }
```
* Abstract Class, Abstract Method
Class that cannot be called by itself, it gives attributes to sublcasses that can be called
```
package com.example.sping_portfolio.Minilab.Minilab4.Dylan;

* //imports
import java.util.ArrayList;
import lombok.Getter;
import java.time.Duration;
import java.time.Instant;

@Getter
abstract class gcf {

    //variables
    Duration timeElapsed;

    //creates list of factors
    public ArrayList<Integer> factor(int num){
        //creates factor storing array
        ArrayList<Integer> factors = new ArrayList<Integer>(2);

        //checks for factors
        for(int i = 1; i<=num; i++)
            if(num % i == 0){
                factors.add(i);
            }
        return factors;
    }

    //requires findgcf method for all gcf classes
    public abstract int findgcf();

    //requires getmethod method for all gcf classes
    public abstract String getMethod();

    //return runtime
    public int getTimeElapsed() {
        return timeElapsed.getNano();
    }
}
```
* Object superclass methods: toString(), compare(), clone()
* //functions that can be performed on variables, toString changes int number into String number temporarily 
```
public static void main(String[] args){
    int number = 20;
    System.out.println(number.toString());
}
```
* Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();
* // This is an example of a superclass with different objects and attributes
* //and then we use a subclass that extends from the main class, having the same attributes from the superclass but can add more of its own statements and code. This is an example of Late binding. 
```
public class Animal {

    static Logger logger = LoggerFactory.getLogger(Animal.class);

    public void makeNoise() {
        logger.info("generic animal noise");
    }

    public void makeNoise(Integer repetitions) {
        while(repetitions != 0) {
            logger.info("generic animal noise countdown " + repetitions);
            repetitions -= 1;
        }
    }
}
public class Dog extends Animal {

    static Logger logger = LoggerFactory.getLogger(Dog.class);
    
    @Override
    public void makeNoise() {
        logger.info("woof woof!");
    }

}

Animal animal = new Animal();

// calling methods of animal object
animal.makeNoise();
animal.makeNoise(3);

// assigning a dog object to reference of type Animal
Animal dogAnimal = new Dog();

dogAnimal.makeNoise();
```

* Polymorphism: any of overloading, overriding, late binding
* //An abstract class has multiple ways to do a function, in this case we use for while, and recursive loops to find a gcf
* //The output and purpose is the same, however 
```
    @Override
        //a recursive function runs itself until its base case is reached
        public int findgcf() {
            //base case
            if (this.num1 % check == 0 && this.num2 % check == 0) {
            return check;
            }

            //run function
            this.check --;
            return findgcf();
         }

    @Override
    public int findgcf() {
        //loops for length of smaller number
        for(int i = 1; i <= this.num1 && i <= this.num2; i++){
            //checks number, if number is a common divisor or both it is stored as gcf
            //larger common divisors replace the previous
            //greatest common divisor is the last ocmmon divisor to be entered as gcf
            if(num1 % i == 0 && num2 % i ==0){
                this.gcf = i;
            }
        }

        //important to return gcf after loop finishes so every value can be checked
        //prevents premature ending of the loop
        return gcf;
    }

     @Override
     public int findgcf() {
        //creates a list of every factor for each of the values
        ArrayList<Integer> factor1 = factor(this.num1);
        ArrayList<Integer> factor2 = factor(this.num2);

        //stops loop when num1 = num2
        while(this.num1 != this.num2){
            //subtracts smaller number from larger number, loops until numbers are equal
            if (num1 > num2){
                num1 -= num2;
            }
            else{
                num2 -= num1;
            }
        }
```

### List of tech terms required to show PBL year-to-date competency
*******************
* [Web API](https://movietalk.nighthawkcodingsociety.com/sam_api), REST, FETCH, Async, Request, Response
* [CRUD](https://movietalk.nighthawkcodingsociety.com/ar2022/admin)