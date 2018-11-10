#  A short brief about polynomial<br/>
Polynomial is just several monom's together that sort by  size(power).<br/>
We will use ArrayList to represent  polynom.<br/>
## constructors:
    public Polynom()  
 this constructor create new ArrayList .  
  
    public Polynom(Polynom_able p1) 
 this constructor get polynom and copy him .
 
     public Polynom(String po)  
 this constructor is the most complicated function in the code. <br/>
 The constructor get polynom like: <br/>
 "[3x^2+2x+3]" -> 3x^2+2x+3  <br/>
 "[4x^5+-2x-2]" ->4x^5+-2x-2    <br/>                                                     
 "[-9x^2—3x+-1]" ->-9x^2—3x+-1 <br/>
 send each time monom to the function add() And in the end the user will get new polynom object .
 
