
## Q:No:1 Make A Stack In Java?

**Solution=**

package stack;

/**

 *

 * @author jannat

 */

public class Stack{
    
   public int [] arr = new int[10];

   public int top;
  
    
public Stack()

{

    this.top= -1;

}

public boolean isEmpty()

{
       
	if(top == -1)

    	    return true; //stack is empty

	else

	    return false; //stack has some element

}


public boolean isFull()

{

	if(top == (arr.length - 1))

    	    return true; //stack is full

	else

	    return false; //stack is not full

}


void push(int num)

{

	if(isFull() == true)

        {


            System.out.println("stack is full no more element can be added");

        }

	else

        {

            top = top + 1;

            arr[top] = num;

        }

	    
}


int pop()

{

    int num = 0;

	if(isEmpty() == true)

       System.out.println("stack is empty not posssible to pop any  element");

	else

	{

	        num = arr[top];

		top = top - 1;

	}

	return num;    

}

void display()

{

	if(isEmpty() == true)

     System.out.println("stack is empty");

	else

	{

		System.out.println("stack elements:");

		for(int i = top; i >= 0; i--)

		    System.out.print(arr[i] + "  ");	

                System.out.println();

	}

	  

}



    public static void main(String[] args) {

        // TODO code application logic here

       

        Stack sObj = new Stack();

       

    sObj.push(10);


    sObj.push(20);


    sObj.push(30);

    sObj.push(40);

    sObj.push(50);

    sObj.push(60);

    sObj.push(70);

    sObj.display();

    System.out.println();

    System.out.println("the value that is pop" +"   " + sObj.pop());

    System.out.println();

    System.out.print("the remaining ");

    sObj.display();

 }

}


### Q:No:2: Get Array And Return in Sorted Form?

**Solution=:**

package sortedarray;


/**

 *

 * @author jannat

 */


public class SortedArray {
    
public int [] arr;


public SortedArray (int [] a)

{

this.arr = a;

}

public void Sort(int [] array)

{

int temp;

for(int i = 0; i < array.length; i++)

{ 

    for(int j = i + 1; j < array.length; j++)

     if( array[j] < array[i])

      {

          temp = array[i];

          array[i] = array[j];

          array[j] = temp;

      }

}

}

public void display()

{ 

for(int i=0; i< arr.length; i++) 

    System.out.print(arr[i] + "  ");

   System.out.println();

}

    public static void main(String[] args) 

    {

        // TODO code application logic here

        int[] ary={52,9,6,48,30}; 

        SortedArray obj= new SortedArray(ary);

        System.out.println("array before sorted");

        obj.display();

         obj.Sort(ary); 

         System.out.println("array in sorted form");

         obj.display();

        
    }
    
}





