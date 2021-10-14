**Caesar Cipher:** The Caesar Cipher is an encryption/decryption method that shifts the alphabet.  For instance, if you have a cipher that shifts by 1, A would become B, B would become C, Z would wrap and become A.  To decrypt that cipher you simply shift by -1.  It is a very simple cipher that is easily broken. We need you to write a utility that Encodes and Decodes a Cipher

Ans:[Image1] https://github.com/keagoncm21/CS101L/blob/main/Assignment6/Screenshots/Code1.PNG
[Image2] https://github.com/keagoncm21/CS101L/blob/main/Assignment6/Screenshots/Code2.PNG
[Image3] https://github.com/keagoncm21/CS101L/blob/main/Assignment6/Screenshots/Output.PNG

There is a main program loop that asks the user if they want to encode/decode a string or quit.
If the user chooses anything other than 1, 2, or Q, they get an error and it tries again.
If they want to encrypt a word or sentence, the program asks for the phrase and then asks for the number to shift by. 
Once the whole string is encrypted, it is outputted to the user.
If they want to decrypt a word or sentence, the program asks for the string and the number to shift by. 
Then, once the whole string is decrypted, it is outputted to the user.
The program goes back to the main menu until the user selects quit(Q).