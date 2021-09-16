```xml
<Operation Class="XmlExtensions.StopwatchStart"/>
```
Note: Do not take the results of the Stopwatch too seriously, there is a lot of randomness that occurs when running patches.

# Description
`XmlExtensions.StopwatchStart` is a patch operation that starts a stopwatch that XML Extensions keeps track of. If the stopwatch is already running, an error will be thrown.

# Example
Here is how to time a patch:
```xml
<Operation Class="XmlExtensions.StopwatchStart"/>
<!--Any patch operations-->
<Operation Class="XmlExtensions.StopwatchStop"/>
```