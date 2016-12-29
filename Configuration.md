Configuration is done through the `BlurAttribute` class.  
For an updated documentation of options, please see its (very simple) [source code](../blob/master/src/Blur.Library/BlurAttribute.cs).

## Clean Up
If `true`, every reference to Blur and Mono.Cecil will be removed from the assembly, allowing it to be safely deployed anywhere without those dependencies.  
If you're building a library that contains custom `BlurVisitor`s, or `IWeaver`s, you'll want to set this property to `false`.

## Visitors
An array of all `BlurVisitor`s that should be executed on your assembly.
If `null`, every `BlurVisitor` that Blur finds will be executed.