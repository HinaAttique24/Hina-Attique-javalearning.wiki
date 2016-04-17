public class Stack 

{
    
     int top;
     int stackSize;
     int stackArr[];

    

Stack (int size )
   
{
        
        this.stackSize=size;

        this.stackArr= new int[stackSize];

        this.top = -1;
    }

public boolean isEmpty()
    
{
        
if(top== -1)
           
        return true;
        
else
           
        return false;
    }

public boolean isFull()
    
{
       
      if (top==(stackSize-1))
                
            return true;
       
     else  
            
            return false;
    }

public void push(int data)

{
    
     if(isFull()==true)
   
        System.out.print("no more");
   
   else
   
         top=top+1;
    
      stackArr[top]=data;
   
}


public void pop()

{
    
       if(isEmpty()==true)
    
        System.out.print("no data");
    
    
    else
    
    {   
        
     top=top-1;
        
    }
    
}    

public void display()


{
    
       if (isEmpty()==true)
       
       System.out.print("The Stack is Empty");
    
    else
   
 {
       
        System.out.print("The Stack's Element");
      
        System.out.println("");
      
        for(int i=top; i>=0; i--)
      
         System.out.println(stackArr[i]);
    
         System.out.print(" ");
    }
    
   
    System.out.println("");

}




public static void main(String[] agrs)


{
   

Stack obj = new Stack(10);
   
obj.push(50);
   
obj.push(40);
   
obj.push(30);
   
.push(20);
   
obj.push(10);
   
.display();
   
   obj.pop();

   obj.pop();

   obj.display();
    
}

}