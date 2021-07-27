# Control Operations
XML Extensions includes a few patch operations in order to add control statements. These operations allow the modder to perform operations for every node in an xpath, or to decide whether or not to apply patch based on an if statement. The operations added are listed below:

`XmlExtensions.ForLoop` - Loops an iterator from a lower bound to an upper bound increasing by a given increment, each time applying the given patch operations.

`XmlExtensions.ForEach` - Loops through all the nodes referenced by a given xpath, and applies an operation for each one while giving the modder access to the specific nodes.

`XmlExtensions.IfStatement` - Applies a given patch based on the value returned by a given `PatchOperationBoolean`.