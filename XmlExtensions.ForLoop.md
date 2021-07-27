```xml
<Operation Class="XmlExtensions.ForLoop">
        <from>default = 0</from>
        <to>default = 1</to>
        <increment>default = 1</increment>
        <storeIn>default = i</storeIn>
        <brackets>default = {}</brackets>
        <apply>
                <!--Operation code here-->
        </apply>
</Operation>
```
# Description
`XmlExtensions.ForLoop` is a patch operation that is meant to imitate the for loops that most programming languages have. It takes a lower bound, upper bound, increment, and XmlContainer as inputs. A variable is looped through the lower bound to the upper bound incrementing by the given amount, each time running the XmlContainer.

The variable defined by `storeIn` and `brackets` is iterated starting from the lower bound and going up to, but not including, the upper bound. Each iteration the iterator variable is increased by the value in `increment`. If this value is negative instead, then the iterator starts from `from - 1` and goes down to `to`, `increment` being subtracted from it everytime. 

# Parameters:
The parameters for `XmlExtensions.ForLoop` are as follows:

`XmlContainer apply`: The patch operations in this container will be run at every iteration of the loop, while storing the current iterator value in the variable defined by `storeIn`.

`string storeIn = "i"`: This is the name of the variable that the iterator value will be stored in.

`string brackets = "{}"`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable.

`int from = 0`: The starting value of the iterator variable.

`int to = 1`: The ending value of the iterator variable. The variable does not end up equaling this value, but stops one value earlier instead.

`int increment = 1`: This value gets added to the iterator at the end of every iteration. If this value is negative, then the iterator starts from `from - 1` and goes down to `to`. 
# Example:

An example using `XmlExtensions.ForEach' is as follows:

JK I can't think of a use for this. Someone might need it at some point.

