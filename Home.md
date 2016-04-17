package javastack;

public class JavaStack {

public int[] stk = new int[10];

public int top;

 JavaStack(){
     this.top = -1;
}

public boolean isEmpty(){
    if(this.top == -1)
        return true;
    else{
        return false;
    }
}

public boolean isFull(){
    if(this.top == (10-1)){
        return true;
    }
    else{
        return false;
    }

}

public void push(int e){
    if(isFull() == true){
        System.out.println("stack is full:");
    }
    else{
        this.top = this.top+1;
       stk[this.top]=e;
    }
}

public int pop(){
    int e = 0;
    if(isEmpty() == true){
       System.out.println("stack is empty:");
    }
    else{
        e = this.stk[this.top];
        this.top = this.top-1;

        System.out.println(e+ " ");
       }    
    return e;
}
public void display(){
    if(isEmpty() == true){
        System.out.println("stack is empty:");
    }
    else{
        System.out.println("stack's elements:");
        for(int i=this.top; i>=0; i--){
            System.out.println(stk[i]);
        }
        System.out.println(" ");    
    }
}


public static void main(String[] args) {
    // TODO code application logic here
    JavaStack obj = new JavaStack();
    obj.push(2);
    obj.push(23);
    obj.push(25);
    obj.pop();
    obj.display();

}
}
