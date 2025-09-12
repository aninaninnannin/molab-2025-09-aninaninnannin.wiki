day 1 documentation: 
I knew that the swfit code is not usally add a semicolon at the end of each line, while, I usally did that. Its like a fromat but sometimes I will forget to do it. Also, the let function means the variable cant change, which i do remember, the python and java scirpt allows you to change the let variables.
New way to add " in a string: \"
_ to make the number easier to read
does the "double-precision floating-point number" means like number 4.00, 3.24, 4.29?

day 2 documentation:
\ means you can add anything you want!
checkpoint1:
let celsius  = 37.0
let Fahrenheit = ((celsius*9)/5) + 32
print("the celsius is \(celsius) and the Fahrenheit is \(Fahrenheit)")

day 3 documentation:
cant create a array like scores = [] right?
when i try to run this code:
let presidents = ["Bush", "Obama", "Trump", "Biden"]
let reversedPresidents = presidents.reversed()
print(reversedPresidents)
the output is :
ReversedCollection<Array<String>>(_base: ["Bush", "Obama", "Trump", "Biden"])
why is that?
swift can do name tag on arrays

day 4 documentation:
checkpoint2:
let dota2PlayerNames = ["Ame", "Maybe", "fy", "sumail", "chalice", "xNova", "xNova"]
print(dota2PlayerNames.count)
let dota2PlayerSet = Set(dota2PlayerNames)
print(dota2PlayerSet.count)

day 5 documentaion:
the < and > for strings means the letter location at alphabet
case and enum are useful functions

day 6 documentation:
use _ instead of i in for loops
checkpoint3:
for i in 1...100 {
    if i % 3 == 0{
        print("\(i) is Fizz")
    }else if i % 5 == 0{
        print("\(i) is Buzz")
    }else if i % 3 == 0 && i % 5 == 0{
        print("\(i) is FizzBuzz")
    }else {
        print(i)
    }
        
}

day 7 documentation:
-> to return things
that part for me is like totally unlearned before, hard
