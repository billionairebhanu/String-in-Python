String-in-Python
Learn String in Python 

\n (backslash n) is called an escape sequence

    print("Start a Sentence.\nThis is new line.\nAnd this is after two lines.")
  
#\n\n - this will do double space

    s = "Line1\nLine2\n"
    print(len(s))
# \n - The newline character counts as a single character. these looks 2 but python interpreter count it 1.

\t(Backslash t) - This will add extra space in same line. 

    print("Name:\tAge:\tCity:")
    print("Alice\t25\tNew York")
    print("Bob\t30\tLondon")

    print(len("a\tb\tc"))

    data = "Item\tPrice\nApple\t$1.00\nBanana\t$0.50"
    print(data)

Concatenation
   
    First_Name = "Kapil"
    Last_Name = "Sharma"
    Full_Name = "Mr. " + "Kapil " + "Sharma"
    print(Full_Name)


    prefix = "Hi"
    suffix = "!"
    count = 3
    result = (prefix + suffix) * count
    print(result)


Method A (Concatenation)

    name = "Pratap"
    age = 25
    greeting = "Hello, " + name + "! You are " + str(age) + " years old."
    print(greeting)

Method B (F-string Formatting)

    greeting = f"Hello, {name}! You are {age} years old."
    print(greeting)

Broken Code:

    number = 100
    message = "The final score is: " + str(number)
    print(message)

INDEXING
  
    s = "PYTHON AI ENGINEER"
    print (s[7])

    print (s[-1])
    print (s[-9])
    print(s[0:])
    print(s[0:6])
    print(s[:-4])
    print(s[-1:-4:-1])
    print(s[0::3])
    print(s[::-2])
    print(len(s))

    r=range(5)
    print(r)


    print(list(range(1,6)))
