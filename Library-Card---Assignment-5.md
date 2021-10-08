**Library Card Check**: The Linda Hall library wants to come up with a new library card numbering system for students.  The card number’s first 5characters areA-Z, which will normally be the first five characters of the student’s name.  The next character at index 5is a string value either 1, 2, or 3 which represents the different schools; SCE, School of Law, or College of arts and Sciences.  The character at index 6is either 1, 2, 3, or 4.  These are the grade levels; Freshman, Sophomore, Junior, and Senior. The next 2 characters are 0-9, and the last character at index 9 is the check digit to verify the previous values.  The last character is also 0-9.

Ans: [Image1] https://github.com/keagoncm21/CS101L/blob/main/Assignment5/Screenshots/Code1.PNG
[Image2] https://github.com/keagoncm21/CS101L/blob/main/Assignment5/Screenshots/Code2.PNG
[Image3] https://github.com/keagoncm21/CS101L/blob/main/Assignment5/Screenshots/Code3.PNG
[Image4] https://github.com/keagoncm21/CS101L/blob/main/Assignment5/Screenshots/Output.PNG

The program will use multiple functions to check if library cards are valid. The user will enter their library card in the main function.
The card number will be put through a series of functions all checking each individual part of the card and if the card has numbers/characters that are not valid, the program will proceed to inform the user what is invalid. The user will be given a chance to re-enter their card or enter another card and the program will continue to see if the cards are valid.