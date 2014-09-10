# The DotNetBuild script pack

ScriptCS uses the concept of script packs to reduce the amount of code you need to write when working with common frameworks.
All you need to do to get a reference to DotNetBuild from within your scriptcs script is:

```C#
var dotNetBuild = Require<DotNetBuildScriptPackContext>();
```

The DotNetBuild script pack will automatically import common namespaces and provides a convenient factory for defining you DotNetBuild targets and configurations.

## Defining targets

Currently there are two methods you can use to define your targets

**With the fluent API:  
`void AddTarget(String name, String description, Action<ITargetBuilder> targetConfigurator);`**

- name: the name of the target, this is the name you use if you want to execute this target or use it as a dependencies from another target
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

Read more about creating [fluent DotNetBuild scripts with ScriptCS](https://github.com/stevenlauwers22/DotNetBuild/wiki/How-do-I-create-a-fluent-DotNetBuild-script-with-ScriptCS).
		
**Without the fluent API:  
`void AddTarget(String name, ITarget target);`**

- name: the name of the target, this is the name you use if you want to execute this target or use it as a dependencies from another target
- target: an instance of the ITarget implementation you want to execute (this is a class that implements the ITarget interface).

Example:

```C#
dotNetBuild.AddTarget("buildRelease", new BuildRelease());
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

Read more about creating [non fluent DotNetBuild scripts with ScriptCS](https://github.com/stevenlauwers22/DotNetBuild/wiki/How-do-I-create-a-non-fluent-DotNetBuild-script-with-ScriptCS).

## Defining configurations

**With the fluent API:  
**`void AddConfiguration(String name, Action<IConfigurationBuilder> settingsConfigurator)`**

- name: the name of the configuration, this is the name you use if you want to apply this configuration when executing your script
- settingsConfigurator: an action that defines all the settings you want to use in your script. [Read more about the IConfigurationBuilder](http://todo)

```C#
dotNetBuild.AddConfiguration("defaultConfig", c 
	=> c.AddSetting("SolutionDirectory", @"..\")
        .AddSetting("PathToXUnitRunnerExe", @"packages\xunit.runners.1.9.2\tools\xunit.console.clr4.exe")
);
```

**Without the fluent API:  
**`void AddConfiguration(String name, IConfigurationSettings settings)`**

- name: the name of the configuration, this is the name you use if you want to apply this configuration when executing your script
- target: an instance of the IConfigurationSettings implementation you want to use in your script (this is a class that implements the IConfigurationSettings interface). You can also subclass the ConfigurationSettings class instead of implementing the IConfigurationSettings interface yourself.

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

At the bottom of your DotNetBuild script you should always call one of these methods:

**With the fluent API:  
**`void RunFromScriptArguments()`**

You'll have to pass in the required script arguments when executing your script.  
The parameter you'll have to pass are:

- target: the name of the target you want to execute. This is the name you used to register this target with DotNetBuild.
- configuration: the name of the configuration you want to apply when executing your script. This is the name you used to register this configuration with DotNetBuild.

Example (run from command line):

```
scriptcs name_of_my_script_file.csx -- target:buildRelease configuration:defaultConfig
```

**Without the fluent API:  
**`void Run(String target, String configuration)`**

- target: the name of the target you want to execute. This is the name you used to register this target with DotNetBuild.
- configuration: the name of the configuration you want to apply when executing your script. This is the name you used to register this configuration with DotNetBuild.

You can use this method if you want to hard code the target you want to execute and the configuration you want to apply.
Except for testing purposes I can't imagine a valid use for this method, so please always use RunFromScriptArguments instead.

Example:

```C#
dotNetBuild.Run("buildRelease", "defaultConfig");
```