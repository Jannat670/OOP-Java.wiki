### QNo1:Abstract Class?

package pkgabstract;

/**

 *

 * @author Jannat

 */

public abstract class Abstract {

    public int n=10;



   public Abstract(int v)

    {

        this.n = v;

        System.out.println("Pakistan");

    }

    public abstract int subNumber(int value1, int value2);

    

    

    public char message()

    {

       System.out.println("Islamia University"); 

       return 0;

    }

}



class Calculation extends Abstract 

{



    public Calculation(int v) 

    {

        super(v);

        System.out.println(v);

    }

    @Override

    public int subNumber(int value1, int value2) 

    {

        int sub;

        sub = value1 - value2;

        return sub;

    }

    

     public static void main (String args[])

    {

        Calculation obj = new Calculation(100);



        System.out.println(obj.subNumber(10, 6));

        System.out.println(obj.message());

    }

    
}


### QNo2: Interface Class?

package javaapplication3.newpackage;


public interface NewInterface {

    int salary = 1000;

    
    public int addNumber (int a, int b);
    
    
}

package javaapplication3.newpackage.newpackage;

import javaapplication3.newpackage.NewInterface;


public class showData implements NewInterface 

{



    @Override

    public int addNumber(int a, int b)

    {

        int c;

        c = a+ b;

        return c;

    }

    

    public static void main (String args[])

    {

        showData ob = new showData();



        System.out.println(ob.addNumber(3, 17));

        System.out.println(salary);


    }

}

