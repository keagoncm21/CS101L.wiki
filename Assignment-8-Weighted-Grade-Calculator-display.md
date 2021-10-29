**Weighted Grade Calculator/Display:** A weighted grade calculator needs to be created. It will display the low, high, mean and standard deviation of the scores.
Along with the total weighted grade. 
The program will provide 8 total options in a menu to the user to navigate the program:     1 -Add Test 2 -Remove Test 3 -Clear Tests 4 -Add Assignment 5 -Remove Assignment 6 -Clear Assignments D -Display Scores Q -Quit

Ans:[Image1]https://github.com/keagoncm21/CS101L/blob/main/Assignment%208/screenshots/Code1.PNG
[Image2]https://github.com/keagoncm21/CS101L/blob/main/Assignment%208/screenshots/Code2.PNG
[Image3]https://github.com/keagoncm21/CS101L/blob/main/Assignment%208/screenshots/Comments.PNG
[Image4]https://github.com/keagoncm21/CS101L/blob/main/Assignment%208/screenshots/Output1.PNG
[Image5]https://github.com/keagoncm21/CS101L/blob/main/Assignment%208/screenshots/Output2.PNG

There are four functions. usrchoice(), addtest(), removetest(), and display().
usrchoice() displays the options and allows the user to decide on their choice. It returns the input of the choice.
addtest() allows the user to input scores to either their tests or assignments based on what option they chose previously. It returns the input of the score.
removetest() takes one parameter. This parameter is the list from Main. It will remove an option from the list based on what a user inputs, then returns the updated list.
display() takes two parameters. The parameters are both lists. The function will do the math for all the scores. It then will display the scores to the user.
The main function is where all the functions are called.