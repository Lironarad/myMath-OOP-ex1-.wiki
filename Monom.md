# A short brief about monom
Monom consists a real number - a that called coefficient.<br/>
A natural number – b that will present the power of the monom.<br/>
In class monom we first declare a and b.<br/>
<br/>
## constructors:<br/>
### public Monom(double a, int b)<br/>
this constructor get a and b and create new monom.<br/>
In this constructor we were make sure that the input is correct and take care about edge cases.
<br/>
The input can be: (4.3,5) , (2,4) , (2,0) and (0,6).<br/>
Wrong input : (3,3.4) ,(4.4,9.5) – because the power is not natural number.<br/>
<br/>
## public Monom(Monom ot)
this is simple copy constructor for monom.<br/>
Example : ("2x^4")->("2x^4").