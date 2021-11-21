**Clock Class**: 
We’ll use our skills to create a clock class that can keeptrack of hours, minutes and seconds.   
Then you should be able to create an instance with values for hour, minutes and seconds.  
You’ll want to make a new class with a __ini__ method.  
You’ll want to set the attributes for hour, minute, and second in the init.


Ans: [Image1]https://github.com/keagoncm21/CS101L/blob/main/Assignment11/Screenshots/Code1.PNG
[Image2]https://github.com/keagoncm21/CS101L/blob/main/Assignment11/Screenshots/Code2.PNG
[Image3]https://github.com/keagoncm21/CS101L/blob/main/Assignment11/Screenshots/Output1.PNG
[Image4]https://github.com/keagoncm21/CS101L/blob/main/Assignment11/Screenshots/Output2.PNG

There is a class called Clock(). This class will have three methods. These methods are __init__, __str__ and tick.
__init__ sets attributes for hour, minute, second, and clocktype.
__str__ returns the time in a 24 hour format style.
tick increments the seconds, minutes, and hours based on the current time.
In the main function the user will enter their inputs for the time and type of clock. A lot of error handling will be used to keep the user's answers on track.
A while loop will be used with the time import to print the time every second. 
