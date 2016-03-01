### Q No.1= What  is class in java?

A class is nothing but a blueprint or a template for creating different objects which defines its properties and behaviors. Java class objects exhibit the properties and behaviors defined by its class. A class can contain fields and methods to describe the behavior of an object.

public class Cube

{

        int length;

	int breadth;

	int height;

	public int getVolume() 

        {

		return (length * breadth * height);

	}

}


### Q No.2= Difference between local variable & class variable in java?


**Local Variable:**

Local variable are declare inside the method, including method parameter. They are temporary and live only as long as the method is on the stack.Access modifier cannot be used for local variable.Local variable are visible only within the declared method, constructor or block.

int onejava()

{

int z = 10;               
                         
int j = 20;

}


**Class Variable:**
   
Class variable also known as static variables and declared with the static keyword in a class but outside a method, constructor or block. Class variables only have one copy that is shared by all the different objects of a class, whereas every object has it’s own personal copy of an instance variable. class variables across different objects can have only one value.


### Q No.3= What is constructor?


A constructor is a special method of a class or structure in object-oriented programming that initializes an object of that type. A constructor is an instance method that usually has the same name as the class, and can be used to set the values of the members of an object, either to default or to user-defined values.

A constructor can be declared using any of the access modifiers. It is mandatory to have a constructor with the right access modifier. However, the compiler supplies a default if an access modifier is not defined in the class. If a constructor is declared as private, the class cannot be created or derived and hence cannot be instantiated. Such a constructor, however, can be overloaded with different sets of parameters. 


### Q No.4= What is getter and setter?

Getter and Setter is an accessors. Accessors are methods that let you read and write the value of an instance variable of an object.
Syntax of Getter adn Setter:

Public int getA()
{

Return this.a;

}

Public void seta()

{

This.a=a;

}


### Q No.5= What is java access and non access modifier?

Modifiers in Java
Modifiers are keywords that are added to change meaning of a definition. In Java, modifiers are catagorized into two types,

1-Access control modifier

2-Non Access Modifier

**1) Access control modifier:**

Java language has four access modifier to control access levels for classes, variable methods and constructor.

**Default :** Default has scope only inside the same package.

**Public :** Public scope is visible everywhere.

**Protected :** Protected has scope within the package and all sub classes.

**Private :** Private has scope only within the classes.




![some thing is wrong](http://www.studytonight.com/java/images/access-modifier.jpg)





**2) Non-access Modifier:**

Non-access modifiers do not change the accessibility of variables and methods, but they do provide them special properties. Non-access modifiers are of 5 types,

**i)**Final

**ii)**Static

**iii)**Transient

**iv)**Synchronized

**v)**Volatile

## Assignment Program Question:

Public Class WhyJava()

{

Private int x;

Private string y;

Private boolean z;

WhyJava(int m)

{

this.x = m;

}

WhyJava(string n)

{

this.y = n;

}

public void setZ(boolean f)

{

this.z = f;

}

Public boolean getZ()

{

return this.z;

}

public static void main (string arg[])

{

WhyJava i = new WhyJava ("java is intresting");

WhyJava j = new WhyJava (10);

}

};


