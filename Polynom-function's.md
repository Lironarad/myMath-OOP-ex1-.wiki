    public void add(Monom m1) 
in this function we will create iterator that go over the monom's in the polynom.<br/>
We will add the monom to the polynom and sort the monom's to save the polynomial attribute. <br/>
the sort function is private.
 <br/>
  <br/>
 Example: m1=(2x^2),polynom=[2x^3+3x-4],answer: [2x^3+2x^2+3x-4]
  <br/>
   <br/>
 Example: m1=(x^4) , plynom=[3x^4+67] , 
 answer: [4x^4+67].
 
    public double f(double x)
 the next function like the one in monom class, get real number and put him inside each monom and return the value of th polynom. <br/>
 in this function we use the f() function from monom on each monom in the polynom. <br/>
 <br/>
  <br/>
 Example: [2x^2+3x+4] , x=2, answer: 18.

    public void add(Polynom_able p1)
 this function get new polynom and add it to the current polynom. <br/>
 Once again we use add() function. 
 <br/>
  <br/>
 Example: m1=[2x^2+3x+2], m2= [3x+45], answer:  [2x^2+6x+47].
 
    public void substract(Polynom_able p1) 
 this function will subtract polynom p1 from the current polynom. <br/>
  in this function we use ,multByCostant().
  <br/>
   <br/>
 Example: m1=[9x^2+6x+3] , m2=[8x^2+8x+3],answer: [x^2-2x].
 
    public void multiply(Polynom_able p1) 
 this function take the polynom p1 and multiply him with the current polynom. <br/>
 in this function we use add(),multByOtherMonom()  and copyPolynom() functions.
  <br/>
   <br/>
 Example: m1 = [x^2+3], m2=[2x^2+1], answer:[2x^4+7x^2+3].

    public boolean equals(Polynom_able p1)
 this function return true if the polynom p1 is equal to the current polynom.
  <br/>
  <br/>
 Example: m1=[2x^2+34x+45] , m2=[2x^3+34x+45],  answer=false.
 Example: m1=[2x^3+34x+4] , m2=[2x^3+34x+4], answer=true; 

    public boolean isZero() 
 this function check if the polynom is equal to 0.

    public double root(double x0, double x1, double eps) 
this function find the closest value x' in the x-axis , when f(x')=0, between two values x0,x1 
 <br/>
  <br/>
    public Polynom_able copy()   
 this function copy polynom, and return the copy.

    public Polynom_able derivative()  
 this function like the one in monom make a derivative but this time on polynom and not only for one monom. <br/>
 we use the derivative function from monom.
  <br/>
   <br/>
 Example: m1=[3x^2+23x+45] , answer: [6x+23]. 

    public double area(double x0, double x1, double eps)
 this function compute the area above the x-axsis and under this polynom between two point [x0,x1].
 <br/>
  <br/>
    public Iterator<Monom> iteretor() 
 iterator over the list of monioms in the polynom.