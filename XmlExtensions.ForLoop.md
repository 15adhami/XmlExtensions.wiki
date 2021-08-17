```xml
<Operation Class="XmlExtensions.ForLoop">
    <storeIn>default = i</storeIn>
    <brackets>default = {}</brackets>
    <from></from>
    <to></to>
    <increment>default = 1</increment>        
    <apply>
        <!--Operation code here-->
    </apply>
</Operation>
```
Warning: Depending on how its used, this operation may have an impact on loading times.

# Description
`XmlExtensions.ForLoop` is a patch operation that is meant to imitate the for loops that most programming languages have. It takes a lower bound, upper bound, increment, and XmlContainer as inputs. A variable is looped through the lower bound to the upper bound incrementing by the given amount, each time running the XmlContainer.

The variable defined by `storeIn` and `brackets` is iterated starting from the lower bound and going up to, but not including, the upper bound. Each iteration the iterator variable is increased by the value in `increment`. If this value is negative instead, then the iterator starts from `from - 1` and goes down to, and including, `to`; `increment` being subtracted from the variable every time. 

# Parameters:
* `XmlContainer apply`: The patch operations in this container will be run at every iteration of the loop, while storing the current iterator value in the variable defined by `storeIn`.

* `string storeIn = "i"`: This is the name of the variable that the iterator value will be stored in.

* `string brackets = "{}"`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable.

* `int from`: The starting value of the iterator variable.

* `int to`: The ending value of the iterator variable. The variable does not end up equaling this value, but stops one value earlier instead.

* `int increment = 1`: This value gets added to the iterator at the end of every iteration. If this value is negative, then the iterator starts from `from - 1` and goes down to `to`. 
# Example:
Here is a generic example of how to use this operation:
```xml
<Operation Class="XmlExtensions.ForLoop">
    <from>0</from>
    <to>4</to>
    <apply>
        <Operation Class="SomePatchOperation">
        </Operation>
        <!--All occurrences of {i} will be replaced by the current value-->
    </apply>
</Operation>
```
