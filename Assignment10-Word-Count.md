**Word Count/Top Ten Words**: In this assignment you will ask the user for a text file to read.  You’ll want to read all the words and output a count of the words that are used the most( We’ll only be concerned with words that have a length greater than 3 ).

Requirements:
●Don’t forget to remove any punctuation from the beginning and ending of the word.    In the previous sentence word should be counted once.  Not word followed by a period.
●Output the top 10 words that are used most.    With the most frequently used words at the top.  Exclude all words that are 3 characters or less.
●Output the number words that appear only once ( How many words are only used once and Only words more than 3 characters ).
●Output how many unique words there are ( Only words more than 3 characters ).
●Recover gracefully from the user providing an invalid file.

Ans: 
[Image1]https://github.com/keagoncm21/CS101L/blob/main/Assignment10/Screenshots/Code.PNG
[Image2]https://github.com/keagoncm21/CS101L/blob/main/Assignment10/Screenshots/Comments.PNG
[Image3]https://github.com/keagoncm21/CS101L/blob/main/Assignment10/Screenshots/Output.PNG

There are 5 functions. 
openfile(): Retrieves a file that is from user input.
cleanwords(): Removes punctuation from words.
wordcount(): Function finds the word count of words used one time each.
toptenwords(): Finds the top ten words that are used the most.
uniquewords(): Finds whe number of words that are used (greater than 3 in length) and doesn't count a word if it appears a second time.