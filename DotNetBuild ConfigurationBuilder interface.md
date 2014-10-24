# The DotNetBuild ConfigurationBuilder

The ConfigurationBuilder is a fluent interface that you will use to specify different settings per Configuration (e.g. different settings for test, acceptance and production) in your fluent DotNetBuild scripts.
The interface looks like this:

```C#
public interface IConfigurationBuilder
{
	IConfigurationBuilder AddSetting(String key, Object value);
}
```

## Methods

### `AddSetting(String key, Object value)`

Settings are stored as key-value pairs.  
The key is the string you'll use to retrieve the setting in your script afterwards.  
The value is an object, so you can put an anything you like here. Generally values are string types.


## Using it

- If you're using the fluent ScriptCS interface: 

	```C#
	dotNetBuild.AddConfiguration("testConfig", c 
		=> c.AddSetting("SolutionDirectory", @"..\")
			.AddSetting("PathToNuGetExe", @"packages\NuGet.CommandLine.2.8.2\tools\NuGet.exe")
			.AddSetting("ConnectionString", @"ConnectionStringForTestingEnvironment")
	);
	
	dotNetBuild.AddConfiguration("acceptanceConfig", c 
		=> c.AddSetting("SolutionDirectory", @"..\")
			.AddSetting("PathToNuGetExe", @"packages\NuGet.CommandLine.2.8.2\tools\NuGet.exe")
			.AddSetting("ConnectionString", @"ConnectionStringForAcceptanceEnvironment")
	);
	```
	
- If you're using the fluent precompiled .NET assembly interface:

	```C#
	"testConfig"
		.Configure()
		.AddSetting("SolutionDirectory", @"..\")
		.AddSetting("PathToXUnitRunnerExe", @"packages\xunit.runners.1.9.2\tools\xunit.console.clr4.exe")
		.AddSetting("ConnectionString", @"ConnectionStringForTestingEnvironment
	
	"acceptanceConfig"
		.Configure()
		.AddSetting("SolutionDirectory", @"..\")
		.AddSetting("PathToXUnitRunnerExe", @"packages\xunit.runners.1.9.2\tools\xunit.console.clr4.exe")
		.AddSetting("ConnectionString", @"ConnectionStringForAcceptanceEnvironment");
	```