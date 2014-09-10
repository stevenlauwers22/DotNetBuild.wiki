# The DotNetBuild script pack

ScriptCS uses the concept of script packs to reduce the amount of code you need to write when working with common frameworks.
All you need to do to get a reference to DotNetBuild from within your scriptcs script is:

> var dotNetBuild = Require<DotNetBuildScriptPackContext>();

The DotNetBuild script pack will automatically import common namespaces and provides a convenient factory for defining you DotNetBuild targets and configurations.

## Defining targets

Currently there are two methods you can use to define your targets

**With the fluent API: `void AddTarget(String name, String description, Action<ITargetBuilder> targetConfigurator);`**

- name: the name of the target, this is the name you use if you want to use this target as a dependencies in another target
- description: the description of the target, gets written to the output by the DotNetBuild runner when you execute your script
- targetConfigurator: an action that configures what should happen when you execute this target. [Read more about the ITargetBuilder](http://todo)

Example:

```C#
dotNetBuild.AddTarget("buildRelease", "Build in release mode", c 
	=> c.Do(context => {
            var solutionDirectory = context.ConfigurationSettings.Get<String>("SolutionDirectory");
			var msBuildTask = new MsBuildTask
			{
				Project = Path.Combine(solutionDirectory, "DotNetBuild.sln"),
				Target = "Rebuild",
				Parameters = "Configuration=Release"
			};

			return msBuildTask.Execute();
		})
);
```

Read more about creating [fluent DotNetBuild scripts with ScriptCS](https://github.com/stevenlauwers22/DotNetBuild/wiki/How-do-I-create-a-fluent-DotNetBuild-script-with-ScriptCS)
		
**Without the fluent API: `void AddTarget(String name, ITarget target);`**

- name: the name of the target, this is the name you use if you want to use this target as a dependencies in another target
- target: an instance the ITarget implementation you want to execute (this is a class that implements the ITarget interface).

```C#
dotNetBuild.AddTarget("buildRelease", new BuildRelease());

public class BuildRelease : ITarget
{
    public String Description
    {
        get { return "Build in release mode"; }
    }

    public Boolean ContinueOnError
    {
        get { return false; }
    }

    public IEnumerable<ITarget> DependsOn
    {
        get { return null; }
    }

    public Boolean Execute(TargetExecutionContext context)
    {
        var solutionDirectory = context.ConfigurationSettings.Get<String>("SolutionDirectory");
        var msBuildTask = new MsBuildTask
        {
            Project = Path.Combine(solutionDirectory, "DotNetBuild.sln"),
            Target = "Rebuild",
            Parameters = "Configuration=Release"
        };

        return msBuildTask.Execute();
    }
}
```

Read more about creating [non fluent DotNetBuild scripts with ScriptCS](https://github.com/stevenlauwers22/DotNetBuild/wiki/How-do-I-create-a-non-fluent-DotNetBuild-script-with-ScriptCS)

## Defining configurations

**`void AddConfiguration(String name, Action<IConfigurationBuilder> settingsConfigurator)`**

TODO

**`void AddConfiguration(String name, IConfigurationSettings settings)`**

TODO

## Running it

At the bottom of your DotNetBuild script you should always call one of these methods:

**`void RunFromScriptArguments()`**

When using this method you'll have to pass in the required when executing your script.
TODO: parameters

**`void Run(String target, String configuration)`**

You can use this method if you want to hard code the target you want to execute and the configuration you want to apply.
Except for testing purposes I can't imagine a valid use for this method, so please always use RunFromScriptArguments instead.