# Description
`XmlExtensions.ForLoop` is a patch operation that is meant to imitate the for loops that most programming languages have. It takes a lower bound, upper bound, increment, and XmlContainer as inputs. A variable is looped through the lower bound to the upper bound incrementing by the given amount, each time running the XmlContainer.

The variable defined by `storeIn` and `brackets` is iterated starting from the lower bound up to, but not including, the upper bound. Each iteration the iterator variable is increased by the value in `increment`. If this value is negative instead, then the iterator starts from `from - 1` and goes down to `to`. 

# Parameters:
The parameters for `XmlExtensions.ForEach` are as follows:

`XmlContainer apply`: The patch operations in this container will be run at every iteration of the loop, while storing the current iterator value in the variable defined by `storeIn`.

`string storeIn = "DEF"`: This is the name of the variable that you want to store the prefix of each xpath in.

`string brackets = "{}"`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable.

`int from = 0`: The starting value of the iterator variable.

`int to = 1`: The ending value of the iterator variable. The variable does not equal this value, but stops one value earlier.

`int increment = 1`: This value gets added to the iterator at the end of every iteration. If this value is negative, then the iterator starts from `from - 1` and goes down to `to`. 
# Example:

An example using `XmlExtensions.ForEach' is as follows

