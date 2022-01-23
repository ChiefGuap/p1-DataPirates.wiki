### Competency means some or all of the following
*******************
1. Wikis, [Jekyll](https://chiefguap.github.io/p1-DataPirates/), or other illustrations showing experience
1. [Running code from within your project](https://movietalk.nighthawkcodingsociety.com)
1. Correct vocabulary used in explanations


### List of tech terms required to show FRQ year-to-date competency
*******************
* Casting, specifically for Division
* Casting, specifically for Truncating or Rounding
* Wrapper Classes, why wrap int, double
* Concatenation, rules on mixed type Concatenation
* Math class, specifically Random usage
* Compound Boolean Expression
* Truth Tables
* De Morgan's Law
* Comparing Numbers
* Comparing Strings
* Comparing Objects
* for loop, enhanced for loop
* while loop versus do while loop
* nested loops
* Big O notation (Hash map, Binary Search, Single loop, Nested Loop)
* Creating a Class, describe Naming Conventions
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