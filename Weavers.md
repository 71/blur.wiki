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
        if (!method.HasBody)
            throw new Exception("The NotNull attribute can only be set on parameters of a method that declares a body.");
        if (parameter.ParameterType.IsValueType)
            throw new Exception("The NotNull attribute can only be set on reference parameters.");

        method.Write().ToStart()
              .LoadArg(parameter.Sequence)
              .IfNull()
                  .Throw<ArgumentNullException>(parameter.Name)
              .End();
    }
}
```

A weaver can also mark different members.

```csharp
[AttributeUsage(AttributeTargets.Field | AttributeTargets.Property)]
public class ExampleAttribute : Attribute, IPropertyWeaver, IFieldWeaver
{
    public void Apply(PropertyDefinition property)
    {
    }

    public void Apply(FieldDefinition field)
    {
    }
}
```