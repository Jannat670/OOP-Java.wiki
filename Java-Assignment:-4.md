### Stack:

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



### Queue:


package Queue;

/**
 *
 * @author Jannat
 */


public class Queue

{

       public int[] q = new int[5];  

	public int front;

	public int rear;



 void enQueue(int ele)

   {

	if(front == -1) 

	    front = 0;

	    

    	if(rear == 5-1) 

    	   System.out.println("overflow");  

  	    

    	else

    	   {

	    	 rear = rear + 1; 

	         q[rear] = ele;  

           }

    }

	   



 int deQueue()

   {

	int e = 0;

	if((front == -1) || (front > rear))

	     System.out.println("underflow");

	   

	else 

	   {

		e = front; 

		front = front +1;  

	   }

		

       return e;

   }



   void display()

   {

	for(int i = front; i <= rear; i++)

	   {

		System.out.println(q[i] + "  ");

		

	   }

   }





 public static int main(String args[]) 

  {

      Queue qob = new Queue();



      qob.enQueue(2);

      qob.enQueue(4);

      qob.enQueue(6);

      qob.enQueue(8);

      qob.deQueue();

      qob.enQueue(10);

      qob.display();

	    	    	

      return 0;


   }


}



