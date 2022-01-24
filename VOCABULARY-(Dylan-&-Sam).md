### Competency means some or all of the following
*******************
1. Wikis, [Jekyll](https://chiefguap.github.io/p1-DataPirates/), or other illustrations showing experience
1. [Running code from within your project](https://movietalk.nighthawkcodingsociety.com)
1. Correct vocabulary used in explanations


### List of tech terms required to show FRQ year-to-date competency
*******************
* Casting, specifically for Division
```
     int num1 = 3;
     int num2 = 4;

     double num3 = (double)num1;
     double num4 = (double)num2;

     System.out.println(num3 / num4);
```
* Casting, specifically for Truncating or Rounding
```
    double num1 = 1.23;
    int int1 = (int)num1;
```
* Wrapper Classes, why wrap int, double
```
    ArrayList<Integer> factor1 = factor(this.num1);
```
* Concatenation, rules on mixed type Concatenation
```
String testString = "This sentence is 5 words long.";
testString = testString.concat("I don't know what to write here.");
System.out.println(testString);
```
* Math class, specifically Random usage
```
    double random = Math.random();
import java.lang.Math;
class testClass {
  int randomRange(int min, int max){  

    int range = (max - min) + 1;     
    return (int)(Math.random() * range) + min;
  }  
  public static void main( String args[] ) {
    testClass obj1=new testClass();    
    int random=obj1.randomRange(1,100); 
    System.out.println(random);
  }
}
```
* Compound Boolean Expression
```
public class TestNum
{
   public static void main(String[] args)
   {
     int num = 5; 
     if (num < 0 || num > 10)
     {
         System.out.println("Value is invalid");
     }
     if (num >= 0 && num <= 10)
     {
         System.out.println("Value is in range 0-10");
     }

   }
}
```
* Truth Tables
![tt}(https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.realdigital.org%2Fdoc%2Fe127ebfa82dbc904b5c0dac5d1adce8e&psig=AOvVaw0qOY__Gr-VnDo7nzwqMq-H&ust=1643091056605000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCNCIh6_dyfUCFQAAAAAdAAAAABAJ)
* De Morgan's Law
```
public class Test1

{
   public static void main(String[] args)
   {
     int x = 1;
     int y = 2;
     if (!(x < 2 || y > 1)) System.out.println("Case 1");
     else System.out.println("Case 2");
   }
}
```
* Comparing Numbers
```
public class equalTest{ 
    public static void main(String[] args) {
        int a = 4;
        int b = 4;
        if(a==b) {
            System.out.println("Equal");
        }else System.out.println("Inequal");
    }
}
```
* Comparing Strings
```
class stringTest{  
 public static void main(String args[]){  
   String str1="Phrase 1";  
   String str2="Phrase 2";  
  
   System.out.println(str1.equals(str2));//false  
   System.out.println(str1.equalsIgnoreCase(str2));//true  
 }  
}  
```
* Comparing Objects
```
public class comparisonTest  
{  
public static void main(String[] args)   
{     
Double x = new Double(22.22);  
Long y = new Long(12345);   
System.out.println("Not equal, return:" + x.equals(y));  
System.out.println("Equal, return:" + x.equals(22.22));  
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
     while(i < 5) {
     System.out.println("Iteration: "+ ++i);
     }
     System.out.println("Test do-while Loop:");
     i=5;

     do {
     System.out.println("Iteration: "+ ++i);
     } while(i < 5);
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
    public ex_db_entity(long id, String testString, int testInt){
        this.id = id;
        this.testString = testString;
        this.testInt = testInt;
    }
```
* Accessor methods, relationship to getter
```
    @Getter does the accessor methods automatically

    public String getId(){
        return id;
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
    //Static
    static String testString;
    static int testInt;

    //Class
    private String testString;
    private int testInt;
```
* Static methods, Class methods
```
    //Static
    public void oilchange(oil)
    {
        if (oil >= 3000)
        {
            System.out.println("You Need an Oil Change");
        }
    }    

    //Class
    public void oilchange()
    {
        if (this.oil >= 3000)
        {
            System.out.println("You Need an Oil Change");
        }
    }
```
* this Keyword
```
    this.num1 = num1;
    this.num2 = num2;
    this.gcf = gcf;
```
* main method, tester methods
```
    public static void main(String[] args){
        System.out.println("test");
    }
```
* Inheritance, extends
```
public class method_for extends factorial{

```
* Subclass constructor, super Keyword
```
public class method_for extends factorial{
    public factorial{
        super(number);
    }
```
* Overloading a method, same name different parameters
```
    public void print(str1){
        System.out.println("your string is: " + str1);
    }

    public void print(str1, str2){
        System.out.println("your string is: " + str1 + " " + str2);
    }
```
* Overriding a method, same signature of a method
```
    @Override
    public int run() {

        if (n <= 2) {
            return n;
        }
        this.number --
        return this.number * run();    
    }


```
* Abstract Class, Abstract Method
```
abstract class factorial {
    public int factorial;

    //requires run method for all factorial subclasses;
    public abstract int run();
}
```
* Object superclass methods: toString(), compare(), clone()
```
public static void main(String[] args){
    int number = 5;
    String number_string = number.toString();
}
```
* Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();
```
    gcfList.add(new method_for(num1, num2));
    gcfList.add(new method_while(num1, num2));
```
* Polymorphism: any of overloading, overriding, late binding
```
//For loop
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

//while loop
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