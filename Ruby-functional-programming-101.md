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
* sumInts: `sum(1,2){|x|x}`
  * `{|x|x}` means that the block takes one parameter named x and passes it to the block. The number of parameters must match the yield call.
  * The block can also be written as:
```ruby
do |x|
  x
end
```
* sumSquares: `sum(1,2){|x|x*x}`
* sumPowersOfTwo: 
```ruby
sum(1,2){|y| 
       def powerOfTwo(x)
          if (x == 0)
            1
          else
            2 * powerOfTwo(x-1)
          end
        end
        powerOfTwo(y)
     }
```
### Popular higher order functions
#### each
* Perform some operation for each element in the collection, functions like a normal “for” loop. 
* `a..b.each {|i| sum = sum + i*i}`
* Same disadvantage of a for loop since it can cause side effects; Not a “pure” functional function
#### inject
* Perform some operation on a collection while retaining an aggregate
* Aka: reduce or fold left in other languages
* The expansion of our sum function used fold right
* Rewriting sumInts can now be done in one line `(a..b).inject(0) {|sum,x| sum + x}`
* sumSquares is now: `(a..b).inject(0) {|acc,i| acc + i*i}`
  * Notice that the name of the the block variables passed to the block can be anything as long as it doesn’t interfere with other in scope variables
* sumPowersTwo is now: 
```ruby
(a..b).inject(0) {|sum,y|
  		def powerOfTwo(x)
     			(x.eql? 0) ? 1 : 2*powerOfTwo(x-1)  					
                end
  		sum + powerOfTwo(y)
	}
```
* Can we simplify further by getting rid of that local recursive function?
  * `(a..b).inject(0) {|sum,y| sum + (1..y).inject(1){|x|x*2}}`
  * Readability is starting to suffer so embedding higher order functions should be done wisely

#### reduce
* Similar to inject but less robust. It lets you apply an operator to all the items in a collection returning the aggregated results
* Rewriting sumInts with reduce gives: `{(a..b).reduce(:+)}`

#### map
* Returns a new array with the results of running the block once for every element in the collection
* `(1..5).map{|x|x.to_f}  # => [1.0, 2.0, 3.0, 4.0, 5.0]`
* Since the method to_f has defined the method to_proc it is possible to cast it to a block and hence rewrite it more concisely: `(1..5).map(&:to_f)  # => [1.0, 2.0, 3.0, 4.0, 5.0]`

#### flatten
* For every element that is an array, extract its elements into the new array
* `[[1,2],[3,4],[5,6]].flatten #=> [1,2,3,4,5,6]`

#### flat_map
* Combination of map and flatten. First runs map and then runs flatten
* `(1..4).flat_map{|e|[e,-e]}  # => [1,-1,2,-2,3,-3,4,-4]`

#### select/reject
* Returns an array containing all elements of the collection for which the given block returns a true value
* `(1..5).select{|num|num.even?}  # => [2, 4]`
* reject is the opposite of select
* `(1..5).reject{|num|num.even?}  # => [1, 3, 5]`

#### count
* If a block is given, count the number of elements yielding a true value.
* `[1, 2, 4, 2].count {|x|x % 2 == 0}  # => [3]`

#### sort_by
* Sort the collection by the criteria passed in the block
* `%w{apple pear fig}.sort_by { |word| word.length} #=> ["fig", "pear", "apple"]`

### Putting it all together:
* Find pythagorean triples
```ruby
def pythagorean_triples   
(1..Float::INFINITY).lazy.flat_map {|z|     
	(1..z).flat_map {|x|       
			(x..z).select {|y|         
				x**2 + y**2 == z**2
			}.map {|y| [x, y, z] }}} 
end 
# show first ten pythagorean triples 
puts pythagorean_triples.take(10).force
```

The presentation can be downloaded as a powerpoint [here](https://github.com/tkaszuba/consulting/raw/master/rubyfunc/ruby_functional.pptx) 
