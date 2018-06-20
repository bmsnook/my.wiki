## Printing Strings
At least in Python 3.6.4:
`a1 = "me"  `  
`a2 = "you"  `  
`print(f"It's just {a1} and {a2}, kid.")  `  
`print("It's just {0} and {1}, kid.".format(a1,a2))  `  
`print("It's just {} and {}, kid.".format(a1,a2))  `  
`print("It's just %s and %s, kid." %(a1,a2))  `  
`print("It's just " + a1 + " and " + a2 + ", kid.")`  
all print  
`It's just me and you, kid.`  

It's not quite printf, but it works:  
`>>> print("The value of pi is %02f" % pi)`  
`The value of pi is 3.141593`  
`>>> print("The value of pi is %.2f" % pi)`  
`The value of pi is 3.14`  
