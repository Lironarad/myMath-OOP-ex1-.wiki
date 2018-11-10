    public double f(double x)
  this function get a real number – x and put is value inside the monom and return the answer that will be a real number. 
  <br/>
  <br/>
  Example : x=3, monom=(2x^3), answer: 54.0;

    public double get_coefficient() ,   public int get_power().
This function's are Getters for the coefficient and power , the  setters are private.

    public void add(Monom m1)
 this function add monom to monom, first the function will check if the power's of both monom's are equal because this is the term that  must be true to add tem togther.<br/>
 If the power's of both monom's are equal the function will put them together .
 <br/>
 <br/>
 Example: m1=(4x^3) , m2=(3x^3) answer: 7x^3.
 
    public void derivative()
 this function will make the derivative operation on monom,  of course we will make sure that the input is legal.
  <br/>
   <br/>
 Example: m1=(4x^2), answer: (8x).
 
    public void multByConstant(int num)
 this function take natural number and multiply him with the coefficient , this function will help us to substract polynom's.
  <br/>
   <br/>
 example: m1=2x^4, num=3, answer: 6x^4.

    public Monom multByOtherMonom(Monom m)
 this function take monom and multiply him by other monom.
 Inside the function we will take care to all edge cases.
  <br/>
  <br/>
 Example : m1=(3x^2), m2=(4x), answer : 12x^3.
 
   
    public String toString()
 the classic way to print sting, in our case is useful to print  monom, and in polynom class - polynom.
  <br/>
   <br/>
  Example: 2x^4.