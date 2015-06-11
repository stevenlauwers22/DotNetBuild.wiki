1. Open the command prompt
2. Navigate to the root of your solution. In this example I'm using the DotNetBuild solution which, on my computer, lives under C:\Projects.

    > cd "C:\Projects\DotNetBuild"

3. Create a folder called .build (or whatever name you chose) to hold your DotNetBuild scripts

    > mkdir ".build"

4. Navigate to the folder you just created and install the required DotNetBuild references

    > cd ".build"  
    > scriptcs -install DotNetBuild.Runner.ScriptCs

    This will download the DotNetBuild ScriptCs runner from NuGet and put it in the packages directory.
    You'll also get a packages.config file that lists all the dependencies you have installed.

    If you got the error below, scriptcs is not installed on your machine.
    Please refer to the [ScriptCS website](http://scriptcs.net/) for more information on how to install scriptcs.

    > 'scriptcs' is not recognized as an internal or external command, operable program or batch file

5. You'll probably also want to install the DotNetBuild.Tasks packages which contains a bunch of reusable actions that you can use from within your build script.

    > scriptcs -install DotNetBuild.Tasks

6. Now everything is set up you can start writing your DotNetBuild script. First thing you need to do is create a new file in the folder you created in step 3. Let's call this file build.csx

    Open up the file with your favorite text editor or IDE and put in the following:

	```C#
	using DotNetBuild.Core.Facilities.Logging;
	using DotNetBuild.Core.Facilities.State;
	using DotNetBuild.Tasks;

	var dotNetBuild = Require<DotNetBuildScriptPackContext>();

	dotNetBuild.AddTarget("ci", "Continuous integration target", t 
		=> t.DependsOn("buildRelease")
			.And("runTests")
	);

	dotNetBuild.AddTarget("buildRelease", "Build in release mode", t 
		=> t.Do(context => {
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

	dotNetBuild.AddTarget("runTests", "Run tests", t 
		=> t.Do(context => {
				var solutionDirectory = context.ConfigurationSettings.Get<String>("SolutionDirectory");
				var xunitExe = context.ConfigurationSettings.Get<String>("PathToXUnitRunnerExe");
				var xunitTask = new XunitTask
				{
					XunitExe = Path.Combine(solutionDirectory, xunitExe),
					Assembly = Path.Combine(solutionDirectory, @"DotNetBuild.Tests\bin\Release\DotNetBuild.Tests.dll")
				};

				return xunitTask.Execute();
			})
	);

	dotNetBuild.AddConfiguration("defaultConfig", c 
		=> c.AddSetting("SolutionDirectory", @"..\")
			.AddSetting("PathToXUnitRunnerExe", @"packages\xunit.runners.1.9.2\tools\xunit.console.clr4.exe")
	);

	dotNetBuild.Run();
	```

    For more detailed information about how to write these scripts, read the [DotNetBuild ScriptCS documentation](https://github.com/stevenlauwers22/DotNetBuild/wiki/DotNetBuild-ScriptCS-interface).
	
    For a more elaborate example, take a look at the [fluent DotNetBuild script with ScriptCS](https://github.com/stevenlauwers22/DotNetBuild/blob/master/DotNetBuild.Build.ScriptCs.Fluent/build.csx) for DotNetBuild itself.

7. Your DotNetBuild script is finished, all you have to do now is run it

    > scriptcs build.csx -- target:ci configuration:defaultConfig