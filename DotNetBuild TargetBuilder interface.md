# The DotNetBuild TargetBuilder

The TargetBuilder is a fluent interface that you will use when you're creating Targets in your fluent DotNetBuild scripts.
The interface looks like this:

```C#
public interface ITargetBuilder
{
	ITargetBuilder ContinueOnError(Boolean continueOnError);
	ITargetDependencyBuilder DependsOn(String target);
	ITargetBuilder Do(Func<TargetExecutionContext, Boolean> executeFunc);
}

public interface ITargetDependencyBuilder 
	: ITargetBuilder
{
	ITargetDependencyBuilder And(String target);
}
```

## Methods

### `ContinueOnError(Boolean continueOnError)`

**Default value:** false  
**Description:**  
When a task fails and ContinueOnError if false, any subsequent tasks in you build script will not be executed. When a task fails and ContinueOnError if true, the error will be written to the output and the next task in you build script will be executed.

### `DependsOn(String target)` & `And(String target)`

**Default value:** nothing  
**Description:**  
Allows you to split up your build script in reusable pieces of functionality (Targets). You can create chains of targets by defining dependencies between them, however you can't have circular dependencies.

### `Do(Func<TargetExecutionContext, Boolean> executeFunc)`

**Default behavior:** does nothing  
**Description:**  
The function that will be executed when you run this target. This function takes in a TargetExecutionContext parameter and returns a boolean that indicates whether the target executed succesfully. The TargetExecutionContext can be used to access runtime configuration properties and script parameters.

## Using it

- If you're using the fluent ScriptCS interface: 

	```C#
	dotNetBuild.AddTarget("ci", "Continuous integration target", t 
		=> t.ContinueOnError(false)
			.DependsOn("buildRelease")
			.And("runTests")
			.Do(context => {
				Console.WriteLine("Hello world");
				return true;
			})
	);
	```
	
- If you're using the fluent precompiled .NET assembly interface:

	```C#
	"ci".Target("Continuous integration target")
		.ContinueOnError(false)
		.DependsOn("buildRelease")
		.And("runTests")
		.Do(context => {
			Console.WriteLine("Hello world");
			return true;
		});
	```