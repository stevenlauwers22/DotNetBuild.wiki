# The DotNetBuild precompiled .NET assembly package

The main entry point for a precompiled DotNetBuild script is an implementation of the `DotNetBuild.Core.IConfigurator` interface. Its signature looks like this:

```C#
public interface IConfigurator
{
	void Configure();
}
```

The class that implements the IConfigurator interface gets detected by the DotNetBuild Assembly runner when you tell it to run your build assembly. There can only be one class in you build assembly that implements this interface, if there are more you'll get an error. The IConfigurator interface defines one method called Configure. This is the main entry point for you to put in your DotNetBuild script.


```C#
using DotNetBuild.Core;

public class Configurator : IConfigurator
{
	public void Configure()
	{
		...
	}
}
```

## Defining targets

You can define targets by using any of the extensions methods DotNetBuild adds to the String class. Currently these are the methods you can use to define your targets.

**With the fluent API:**  
`ITargetBuilder Target(this String name);`

- name: the name of the target, this is the name you use if you want to execute this target or use it as a dependencies from another target
- returns: a target builder. [Read more about the ITargetBuilder](http://todo)

`ITargetBuilder Target(this String name, String description);`

- name: the name of the target, this is the name you use if you want to execute this target or use it as a dependencies from another target
- description: the description of the target, gets written to the output by the DotNetBuild runner when you execute your script
- returns: a target builder. [Read more about the ITargetBuilder](http://todo)

Example:

```C#
"buildRelease"
	.Target("Build in release mode")
	.Do(context =>
	{
		var solutionDirectory = context.ConfigurationSettings.Get<String>("SolutionDirectory");
		var msBuildTask = new MsBuildTask
		{
			Project = Path.Combine(solutionDirectory, "DotNetBuild.sln"),
			Target = "Rebuild",
			Parameters = "Configuration=Release"
		};

		return msBuildTask.Execute();
	});
```

Read more about creating [fluent DotNetBuild scripts as a precompiled .NET assembly](https://github.com/stevenlauwers22/DotNetBuild/wiki/How-do-I-create-a-fluent-DotNetBuild-script-as-a-precompiled-.NET-assembly).
		
**Without the fluent API:**  
`void Target(this String name, ITarget target);`

- name: the name of the target, this is the name you use if you want to execute this target
- target: an instance of the ITarget implementation you want to execute (this is a class that implements the ITarget interface).

Example:

```C#
"buildRelease".Target(new BuildRelease());
```

```C#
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

Read more about creating [non fluent DotNetBuild scripts as a precompiled .NET assembly](https://github.com/stevenlauwers22/DotNetBuild/wiki/How-do-I-create-a-non-fluent-DotNetBuild-script-as-a-precompiled-.NET-assembly).

## Defining configurations

You can define configurations by using any of the extensions methods DotNetBuild adds to the String class. Currently these are the methods you can use to define your targets.

**With the fluent API:**  
`IConfigurationBuilder Configure(this String name);`

- name: the name of the configuration, this is the name you use if you want to apply this configuration when executing your script
- returns: a configuration builder. [Read more about the IConfigurationBuilder](http://todo)

```C#
"defaultConfig"
	.Configure()
	.AddSetting("SolutionDirectory", @"..\")
	.AddSetting("PathToXUnitRunnerExe", @"packages\xunit.runners.1.9.2\tools\xunit.console.clr4.exe");
```

**Without the fluent API:**  
`void Configure(this String name, IConfigurationSettings settings);`

- name: the name of the configuration, this is the name you use if you want to apply this configuration when executing your script
- settings: an instance of the IConfigurationSettings implementation you want to use in your script (this is a class that implements the IConfigurationSettings interface). You can also subclass the ConfigurationSettings class instead of implementing the IConfigurationSettings interface yourself.

```C#
"defaultConfig".Configure(new DefaultConfigurationSettings());
```

```C#
public class DefaultConfigurationSettings : ConfigurationSettings
{
    public DefaultConfigurationSettings()
    {
        Add("SolutionDirectory", @"..\");
        Add("PathToXUnitRunnerExe", @"packages\xunit.runners.1.9.2\tools\xunit.console.clr4.exe");
    }
}
```

## Running it

You'll have to pass in the required script arguments when executing your script.  
The parameter you'll have to pass are:

- assembly: the assembly that contains your DotNetBuild script.
- target: the name of the target you want to execute. This is the name you used to register this target with DotNetBuild.
- configuration: the name of the configuration you want to apply when executing your script. This is the name you used to register this configuration with DotNetBuild.

Example (run from command line):

> .\packages\DotNetBuild.Runner.Assembly.1.0.0\tools\net45\DotNetBuild.Runner.Assembly.exe assembly:.\Build\bin\Debug\Build.dll target:buildRelease configuration:defaultConfig