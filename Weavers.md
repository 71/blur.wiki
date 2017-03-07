The weaver is the most important part of Blur.  
A weaver is an `Attribute` that can weave the member it marks during compilation.

### Example
```csharp
// The classic [NotNull] attribute in 16 lines!
[AttributeUsage(AttributeTargets.Parameter)]
public sealed class NotNullAttribute : Attribute, IParameterWeaver
{
    public void Apply(ParameterDefinition parameter, MethodDefinition method)
    {
        if (method.IsExternal())
            throw new Exception("The NotNull attribute can only be set on parameters of a non-external methods.");
        if (parameter.ParameterType.IsValueType)
            throw new Exception("The NotNull attribute can only be set on non-value-type parameters.");

        method.Write().ToStart()
              .LoadArg(parameter)
              .IfNull()
                  .Throw<ArgumentNullException>(parameter.Name)
              .End();
    }
}
```

A weaver can also mark different members.

```csharp
[AttributeUsage(AttributeTargets.Field | AttributeTargets.Property)]
public class ExampleAttribute : Attribute, IPropertyWeaver, IMethodWeaver
{
    public void Apply(PropertyDefinition property)
    {
        this.Apply(property.GetMethod);
        this.Apply(property.SetMethod);
    }

    public void Apply(MethodDefinition method)
    {
        // Do something magical...
    }
}
```