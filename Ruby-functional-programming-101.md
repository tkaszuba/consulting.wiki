# Functional Programming basics in Ruby
Presentation that I did for a client on the basics of functional programming using Ruby including examples. 
## Imperitive
### Case Study 1
Write a function to sum all integers between two given numbers a and b
```ruby
def sumInts(a,b)
    sum = 0
    while a <= b  do
        sum = sum + a
        a = a + 1
    end
    sum
end
```
### Case Study 2
Write a function to sum the squares of all integers between two given numbers a and b
```ruby
def sumSquares(a,b)
    sum = 0
    for i in a..b
        sum = sum + i*i
    end
    sum
end
```
### Case Study 3
Write a function to sum the powers 2n of all integers n between two given numbers a and b
```ruby
def sumPowersOfTwo(a,b)
    sum = 0
    for i in a..b
        x = 1
        for j in i..b
            x = x*2
        end
        sum = sum + x
    end
    sum
end
```
## Recursive
### Case Study 1
Write a function to sum all integers between two given numbers a and b
```ruby
def sumInts(a,b)
    if a > b
        0
    else
        a + sumInts(a+1,b)
    end
end
```
#### Expanding the Recursive Call
* sumInts (1,3)
  * if (1>3) 0 else 1 + sumInts(1+1,3)
  * 1 + sumInts(2,3)
  * 1 + (1 + sumInts(2+1,3))
  * 1 + (1 + (1 + sumInts(3,3)))
  * 1 + (1 + (1 + (0)))

### Recursion and State
Two ways to save state between function calls:
* Imperative style (mutable vars, can cause side effects)
* Functional style (immutable accumulators)
```ruby
def sumInts(a,b,acc)
  if a > b
    acc
  else
    acc = acc + a
    puts "Current total = #{acc}"
    sumInts(a+1,b,acc)
  end
end
```

### Case Study 2
Write a function to sum the squares of all integers between two given numbers a and b
```ruby
def sumSquares(a,b)
    def squae(x)
        x*x
    end
    if (a>b)
        0
    else
        square(a) + sumSquares(a+1,b)
    end
end
```
### Case Study 3
Write a function to sum the powers 2n of all integers n between two given numbers a and b
```ruby
def sumPowersOfTwo(a,b)
    def powerOfTwo(x)
        if (x == 0) 1 else 2 * powerOfTwo(x-1) end
    end
    if (a >b)
        0
    else
        powerOfTwo(a) + sumPowersOfTwo(a+1,b)
    end
end
```
### Common Pattern
* All cases are instances of &Sigma; f(n)
* We can factor out the common pattern by defining a higher order sum function
```ruby
def sum (a,b,&fcn)
  if (a>b)
    0
  else
    yield(a) + sum(a+1,b,&fcn)
  end
end
```
## Higher Order Functions
* Functions can be passed like variables 
  * Function Pointers in C/C++
  * Delegates in C#; Basis of R
* Sum is a higher order function because it takes another function as an argument 
* Higher order functions are the meat of functional programming as they allow you to abstract patterns or delegate behavior

### Ruby Blocks
* A ruby block is a block of code that can be passed to a function
* Also known as a closure or an anonymous function in different languages
  * Ruby can create both a closure and an anonymous function using proc or lambda constructs
* Simple block: `{ puts "Hello, World!" }`
* Ruby block function parameters are defined by prefixing the variable name with “&”
* Evaluation of the block variable is done with the keyword “yield”. 
```ruby
def sum (a,b,&fcn)
  if (a>b)
    0
  else
    yield(a) + sum(a+1,b,&fcn)
  end
end
```
### Calling Sum Method
* Sum method delegates it’s behavior to passed block
* `sum(1,2){|x|x} #sumInts`
* `{|x|x}` means that the block takes one parameter named x and passes it to the block. The number of parameters must match the yield call.
* The block can also be written as:
```ruby
do |x|
  x
end
```




The presentation can be downloaded [here](https://github.com/tkaszuba/consulting/raw/master/rubyfunc/ruby_functional.pptx) 
