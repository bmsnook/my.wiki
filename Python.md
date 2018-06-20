# Printing

## Printing Strings
### Mixing Variables With Strings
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

## You Don't Know What You Have 'Til It's Gone (printf)
### Simulating printf (part 1: variables)  
The closest Python offers to a familiar printf:  
`>>> print("The value of pi is %02f" % pi)`  
`The value of pi is 3.141593`  
`>>> print("The value of pi is %.2f" % pi)`  
`The value of pi is 3.14`  
`>>> print("The value of pi is %.2f and 2*pi is %.2f" %(pi,pi*2))`  
`The value of pi is 3.14 and 2*pi is 6.28`  
`>>> print("You can round pi (%f) to an integer (%d)." %(pi,pi))`  
`You can round pi (3.141593) to an integer (3).`  

Trying to extend pi past 15 decimal places will make your eyes bleed, or at least cry, if you've memorized pi at all. Avoid crying by limiting to 15 places, which is also the default for str and repr, apparently.  
`>>> print("You can specify how far to extend pi (%.15f)." %pi)`  
`You can specify how far to extend pi (3.141592653589793).`  
`>>> print("Interestingly, a string shows more of pi by default: %s" %pi)`  
`Interestingly, a string shows more of pi by default: 3.141592653589793`  
`>>> print(f"Using repr() is, perhaps predictably, the same: {repr(pi)}.")`  
`Using repr() is, perhaps predictably, the same: 3.141592653589793.`  

### Simulating printf (part 2: printing without newline)  
Add an `end=''` argument to print to prevent a CR/LF and add `flush=True` to prevent buffering.  
`for i in range(0,10):`  
`  print('.', end='', flush=True)`  
`  time.sleep(2)`  

