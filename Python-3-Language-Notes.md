import module
from module import function
from module import function as alias

help()
help(object)
str(object) converts to string
len(string) length of string
specifying other numbers in other bases:
decimal - no preceding 0
binary - preface with 0b
octal - preface with 0o
hexadecimal - prefice with 0x
int(object) convert to int
int(object, base) 

python floats
* IEEE-754 precision (64-bit)
* 53 bits of binary  precision
* 15 to 16 bits of decimal precision
Any literal number containing a decimal or e sufficx
3.125
3e8
1.616ee-35
float(int or str) convert to float
float("nan")
float("inf")
float("-inf")

None (null)  Never printed in REPL
a = None
a is None  => True
bool type either True or False
boo(object) conver to bool
0, empty string, empty list, empty tuple, and None are falsey all other truthy
bool("False") and bool("True") are both true.
Relational operators: == != < > <= >=

if expr:
    do indented stuff here
else:
    do indented stuff here

if expr:
    do indented stuff here
elif expr:
    do indented stuff here
else:
    do indented stuff here

while expr:
    do indented stuff here

break breaks out of innermost loop

^C (control-C) gets out of an endless loop

augmented assignment operator
```pytyhon
+=
-=
`*=`

+ - * / 
% # modulus
// # integer division`
```

input() returns the input from the user via \<stdin\>
