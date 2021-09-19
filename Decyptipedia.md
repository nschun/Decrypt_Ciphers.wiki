Decrypt_Ciphers Wikipedia

----------------------------------------------------------------------------------------------------------------------------------------------

1
    1.1 Introduction
2
    2.1 Vigenere Cipher
    2.2 Finding the Key's Length
        2.2.1 Non-Alphabetic Character Removal: Overview
        2.2.2 Non-Alphabetic Character Removal: Closeup
        2.2.3 Key Length: Overview
        2.2.4 Key Length: Closeup
        2.2.5 Wrap up

----------------------------------------------------------------------------------------------------------------------------------------------

Introduction

    Everything starts small. When I first started this project, I was just trying to decrypt a little cipher I found in a Gravity Falls journal. Slowly, it evolved to what it is now. Program by program, line by line. I decided to use Python, the coding language, to decipher it because it is mindblowingly tedious to try to do it by hand. I was just a beginner at programming, but with a little help, I squeezed out my first programs: Vigenere decryption with an unknown key. At the beginning, it seemed quite a daunting task to complete, but soon I discovered what the beauty of Python is: anyone can learn it. 
    In this Decryptipedia, I want to give a thorough explanation of how my programs work so you can make something similar too. I'll cover every one of my programs with in-depth detail, explaining all the mechanisms that make them tick. So, let's get started!

Chapter One: The Vigenere Cipher

    We'll be starting off with the first program I made: the Vigenere Cipher. First, we'll get a good sense of what this cipher is. All ciphers have a key or a table/chart, and this is no exception. In fact, it has both! The plaintext (what you want to encrypt) is plugged into a 26 by 26 character table. Each row is the alphabet but shifted one more character to the right than the row above it (the top row starting at no shift), and each collumn following the same route. The table is attatched to the Decrypt_Ciphers repository here: 

https://github.com/nschun/Decrypt_Ciphers/commit/a0caf2bda8a00051429ea885e2544f94db8a44e8

Note: This table has headers. Ignore the first row and collumn. 

    This table works like a multiplication table: a letter of the plaintext gets matched up with the same letter in the top row, and a letter of the key (that is the same number of letters from the start e.g. Hello and Apple: H is 1st letter, A is also 1st letter) gets matched up with the same letter in the leftmost collumn. Then, just like two factors, both letters are matched up on the table, drawing straight lines from one to the other and seeing where they intersect, e.g. E and O would make S. The intersecting character is then recorded as a letter of the plaintext (if this is the 5th letter of the plaintext, this will be the 5th letter of the ciphertext). This works for when the plaintext and key are the same length, but how about when they are not? If the key is shorter, then the key is repeated until it matches the length of the plaintext (e.g. Hello and Hi would be Hello and HiHiH). If it is longer, then it is reduced to the length of the plaintext (e.g. Ciao and Hello would be Ciao and Hell). So "I understand Vigenere Cipher" with key of "Encryption" would be "M hpucglboah Ikxccxzs Pmcjvp". Decryption is simply repeating this process using the ciphertext in place of the key. However, we need to be able to do it without a known key. Is this possible? Yes, and it all starts with finding the key's length. 

Chapter Two: Finding the Key's Length

Non-Alphabetic Character Removal: Overview

Let's start out with the first chunk of code: 


Cipher_Text = """WML, HAEXRV SCL ZETTT! OPWCLVR ZTZR. M'E RCEVWCBYC DXDVRY XV GLW NMNV 1883, SCL V LAS BUMK AMGXWG QA LGEMF XZPB VX ODCY..."""

def Remove_NonAlpha(Cipher_Text):
    NonAlpha = list("")
    for Index in range(len(Cipher_Text)):
        if Cipher_Text[Index].isalpha():
            NonAlpha.append(Cipher_Text[Index])
    NonAlpha = str(NonAlpha)
    return NonAlpha


Note: Because I can't fit the whole ciphertext here as it is 2508 characters long, I'm going to just take the first bit. 

     In this chunk of code, we convert this ciphertext into one that has only alphabetical characters. To do this, we will need to look at each character and determine if it is a letter in the alphabet or not. This is vital for future processes. 

Non-Alphabetic Character Removal: Closeup

    Lets start at the top. A variable (basically a named can of data), Cipher_Text, is defined. Then, it defines a function (a block of code that can be shorthanded to just a name and commenced later), which consists of a loop (a repeating chunk of code) which consist of an if statment (a yes or no question). 
    The first line shows the variable Cipher_Text being defined. A defining statement must be done in the following format: VariableName = Data. The data can come in few basic types (there are more, but that's for more advanced programming): Integers, floats, lists, strings, and  dictionaries. You can tell what they usually by seeing what they are enclosed in. If it is a bracket ([Data]), then it is a list. If it is a curly bracket ({Data}), then it is a dictionary. If it is a single quote, double quote, triple single quote, or triple double quote ('Data', "Data", '''Data''', """Data""") then it is  a string. We can tell that this is the case. 
    Strings are messages or sentances that have no other value except the message itself. Basically, if we defined the variable Data as 3, and asked Python what Data was, it would return 3, not 'Data'. If you defined Data as 'Data', then you would get 'Data' as a result. Since we want the Cipher_Text to literally be the ciphertext, we enter the ciphertext into this variable definition. 
    Why are these in triple double quotes? To know that, we need to understand the basic rules of string grammer. If you have a single quote to start it, for example, you cannot end with a double quote. They need to match. Similarly, if you have a apostraphe in a string encased with single quotes, ('Words like I'm, for example.') it will think that your string is 'Words like I' when it detects the single quote. Then, it will find "m, for example.'" and label it as undefined (not shown anywhere before, has no meaning, is confusing) and halt the program while printing a syntax error message. In this program's Cipher_Text, there exists not only a single quote, but a double quote as well. If you had one or the other, you could use the other character to enclose it ('"', "'"), but this wouldn't work, as both are included. Therefore, triple double quotes are used. Triple single quotes are often used to write comments inside functions (sentences that explain things to the user of the program, e.g. you, and are skipped over by the computer) and may be confusing to people, so triple double quotes are the best option here. 
    Next, we spot this program:

def Remove_NonAlpha(Cipher_Text):

    Def is short for Define. It is used for defining a function, or a block of code that can be called later on using just a short peice of code. After that, we name our function. Remove_NonAlpha is shown here as the name. Remember that function name will end after a space, so use underscores instead or avoid names that include spaces altogether. After the name, we see the variable Cipher_Text enclosed within parenthesis. To understand this, we need to understand how functions work. 
    Every function is called in this format:

FunctionName(RequiredInputData)

    The FunctionName is read and the function is identified. Then, in parenthesis, input data is entered into the function. In this case, it's  Cipher_Text. Back up at the function definition, we define what we want to be entered into the function. However, since the RequiredInputData is only a variable used inside the function, it does not need to be the same name as the name of the variable you're putting in (e.g. FunctionName)


The first thing we want to do is to split the ciphertext up into trigaphs. Trigaphs are three letter long chunks. Trigaphs can overlap (e.g. Hello can have hel, ell, and llo). Then, each trigaph is compared to each other trigaph in the entire ciphertext. Each matching trigaph is then 
