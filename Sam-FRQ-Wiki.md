- [Github repo for this project](https://github.com/samkoenig9/CSA-FRQs)
- [Link to Repl.it with all FRQs](https://replit.com/@SamKoenig/Sam-FRQs#Main.java) (also embedded on my individual page)

# How to run
- [Video for how to run](https://drive.google.com/file/d/1gEjOgxHrNZ41bC8mfAiRQo-5rZYXbgOP/view?usp=sharing)
- Click RUN to run FRQ menu or click the file icon on the left to view code

# FRQ Reflections

## FRQ 2: Objects
- Simple FRQ where we created and initialized objects
```
public void display() {
 System.out.println(sequence); //prints sequence
}
```
- Creating an object from a class
```
LightSequence GradShow = new LightSequence("0101 0101 0101");
```
- Calling object
```
String resultSeq = GradShow.insertSegment("1111 1111", 4);
```

## FRQ 3: Boolean Expressions and If Statements
- User input FRQ where we set starting coordinates and drew a square on a coordinate plane. This one was fairly difficult but we had help from teacher's starting code

      ```   // starting coordinates
        const x = width*.5 ;
        const y = height*.5 - unit*4;
        // length of sides is 4 units
        const l = unit*4;

        // drawing square
        ctx.beginPath();
        ctx.moveTo(x+(returnNumber()), y+(returnNumber2()));
        ctx.lineTo(x, y+l);
        ctx.lineTo(x+l, y+l);
        ctx.lineTo(x+l, y);
        ctx.lineTo(x, y);
        ctx.stroke(); ```

## FRQ 4: Iteration
- Loops FRQ; this one was fairly simple but there was one or two parts that I struggled a little bit on.

- While loop that repeats until a condition is met
```
while (round <= maxRounds && p1coins >= 3 && p2coins >= 3) {
 ...
}
```

## FRQ 5: Writing Classes
- Just about writing classes, this one was easy but I also learned a few things from it.

```
public String getHostName(){
 return hostName;
}
```
- Setter that changes the class var
```
public void setAddress(String address)
{
 this.address = address;
}
```

## FRQ 6: Arrays
- I already knew a bit about arrays so this was was mostly straightforward.
- Arrays have set lengths but Arraylists do not 
```
ArrayList<String> list = new ArrayList<String>();

list.add(userWord);
list.add(userWord2);
```

## FRQ 7: Array Lists
- Same with the last one, I already knew a bit about arraylists but I got more practice from this one
- In this we had to add and remove from an arraylist

```
  public static void main(String[] args){
        ArrayList<String> possibleNames = new ArrayList<String>();
        possibleNames.add("test");
        possibleNames.add("test1");
        possibleNames.add("test2");
        possibleNames.add("test3");

        ArrayList<String> usedNames = new ArrayList<String>();
        usedNames.add("test2");
```
## FRQ 8: 2D Arrays
- 2d Array notation for calling a value: 2dArray[x][y]
```
plot = farmPlots[i][j];
```
- Declare compound boolean variable
```
private frq8[][] farmPlots;
```

## FRQ 9: Inheritance
- Class named PictureBook, we used extend to take data from another class, and then we used super to pull from a class in a different file

```
public class PictureBook extends Book {
	private String illustrator;
	
	public PictureBook(String t, String a, String i) {
		super(t, a);
		illustrator = i;
	}

	public String printBookInfo() {
		return super.printBookInfo() + " and illustrated by " + illustrator;
	}

	public static void main(String[] args) {
		Book book1 = new Book("Frankenstein", "Mary Shelley");
		Book book2 = new PictureBook("The Wonderful Wizard of Oz", "L. Frank Baum", "W.W. Denslow");
		System.out.println(book1.printBookInfo());
		System.out.println(book2.printBookInfo());
	}
}
```


## FRQ 10: Recursion
- I wasn't so good with recursive functions so I had to get some help on this one, but I learned from it and it was good practice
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
- Condition is called a base case