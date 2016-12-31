The `BlurVisitor` abstract class adds the ability to edit every member in an assembly.  
Simply override any of its methods to edit it.

**Important**: A visitor **must** declare a parameter-less constructor.

### Example
```csharp
public class RunnerVisitor : BlurVisitor
{
    public override int Priority => 900;

    private RunnerVisitor() : base(ProcessingState.After)
    {
    }

    protected override void Visit(TypeDefinition type)
    {
        type.Fields.RemoveAt(0);
    }
}
```