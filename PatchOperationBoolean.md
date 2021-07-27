These patches are only used when a different patch operation requires a `PatchOperationBoolean`. None of these operations do anything by themselves.

`XmlExtensions.And` - Returns `true` if both of the given `PatchOperationBoolean` statements return `true`.

`XmlExtensions.Or` - Returns `true` if at least one of the given `PatchOperationBoolean` statements return `true`.

`XmlExtensions.Not` - Returns `true` if the given `PatchOperationBoolean` statement returns `false`.

`XmlExtensions.Comparision` Returns whether or not a relation is satisfied between two different values.