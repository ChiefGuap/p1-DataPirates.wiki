### Competency means some or all of the following
*******************
1. Wikis, [Jekyll](https://chiefguap.github.io/p1-DataPirates/), or other illustrations showing experience
1. [Running code from within your project](https://movietalk.nighthawkcodingsociety.com)
1. Correct vocabulary used in explanations


### List of tech terms required to show FRQ year-to-date competency
*******************
* Casting, specifically for Division
```
    int num1 = 10;
    int num2 = 5;

    double dub1 = (double)num1;
    double dub2 = (double)num2;

    System.out.println(dub1 / dub2);
```
* Casting, specifically for Truncating or Rounding
```
    double dub1 = 9.999;
    int int1 = (int)dub1;
```
* Wrapper Classes, why wrap int, double
```
    ArrayList<Integer> factor1 = factor(this.num1);
```
* Concatenation, rules on mixed type Concatenation
```
// This method acts on the first string and then takes the string to combine as a parameter:
String myString = " I have decided to stick with love.;
myString = myString.concat(" Hate is too great a burden to bear.");
System.out.println(myString);
```
* Math class, specifically Random usage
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
```
public class Test1
// They show how to handle the negation of a complex conditional, which is a conditional statement with more than one condition joined by an and (&&) or or (||), such as (x < 3) && (y > 2).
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
```
public class ObjectComparisonExample  
{  
public static void main(String[] args)   
{  
//creating constructor of the Double class   
Double x = new Double(123.45555);  
//creating constructor of the Long class   
Long y = new Long(9887544);  
//invoking the equals() method   
System.out.println("Objects are not equal, hence it returns " + x.equals(y));  
System.out.println("Objects are equal, hence it returns " + x.equals(123.45555));  
}  
}  
```
* for loop, enhanced for loop
```
    for (int i = 0; i < array.length; i++) {
        System.out.println(array[i]);

    for (int value : array) {
        System.out.println(array);
}
```
* while loop versus do while loop
```
   while (count < 11) {
        System.out.println("Count is: " + count);
        count++;
    }
    do {
        System.out.println("Count is: " + count);
        count++;
    } while (count < 11);
```
* nested loops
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
```
    for (int i=0 ;i<n; i++){
    - big o = n
```
* Creating a Class, describe Naming Conventions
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
```
//constructor
public method_for(int num1, int num2) {
    this.num1 = num1;
    this.num2 = num2;
    this.gcf = gcf;
}
```
* Accessor methods, relationship to getter
```
@Getter does the accessor methods automatically

    public String getMake(){
        return make;
    }
```
* Mutator methods, relationship to setter, describe void return type
```
   @Setter does mutator method automatically

    public void setId(long id){
        id = this.id;
    }
```
* Static variables, Class variables
```
    private String article_name;
    private int rating;
    private int review_total;
```
* Static methods, Class methods
```
public double avg(){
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
* this Keyword
```
    public average(int[] values){
        this.values = values;
    }
```
* main method, tester methods
```
    public static void main(String[] args){
        System.out.println("Hello World!");
    }
```
* Inheritance, extends
```
public class method_for extends gcf{
```
* Subclass constructor, super Keyword
```
    super(int num1, int num2);
```
* Overloading a method, same name different parameters
```
    public int multiply(int x, int y){
        return x * y;
    }

        public double multiply(double x, double y){
        return x * y;
    }
```
* Overriding a method, same signature of a method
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
```
package com.example.sping_portfolio.Minilab.Minilab4.Dylan;

//imports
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
```
public static void main(String[] args){
    int number = 20;
    System.out.println(number.toString());
}
```
* Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();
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