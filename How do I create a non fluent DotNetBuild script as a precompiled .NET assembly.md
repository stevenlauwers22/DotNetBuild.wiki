1. Open your solution in Visual Studio
2. Add a new class library project called 'Build' (or whatever name you chose) to your solution
3. Open the NuGet Package Manager and install the required DotNetBuild references into the project you just created

    > Install-Package DotNetBuild.Runner.Assembly

    This will download the DotNetBuild Assembly runner from NuGet and put it in the packages directory.

4. You'll probably also want to install the DotNetBuild.Tasks packages which contains a bunch of reusable actions that you can use from within your build script.

    > Install-Package DotNetBuild.Tasks

5. Now everything is set up you can start writing your DotNetBuild script. First thing you need to do is add a new class and implement the `DotNetBuild.Core.IConfigurator` interface.

    Open up the file with your favorite text editor or IDE and put in the following:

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
	
	The class that implements the IConfigurator interface gets detected by the DotNetBuild Assembly runner when you tell it to run your build assembly. There can only be one class in you build assembly that implements this interface, if there are more you'll get an error. The IConfigurator interface defines one method called Configure. This is the main entry point for you to put in your DotNetBuild script.

6. Lets put in the following code in the Configure method of our IConfigurator implementation
    
	```C#
	"ci".Target(new CI());
	"defaultConfig".Configure(new DefaultConfigurationSettings());
	```
	
	At this moment you'll still get red squiggly lines, because the classes we're registering don't exist yet.
	So let's add the CI, Deploy and DefaultConfigurationSettings to your build assembly too.
	
	```C#
	public class CI : ITarget
    {
        public String Description
        {
            get { return "Continuous integration target"; }
        }

        public Boolean ContinueOnError
        {
            get { return false; }
        }

        public IEnumerable<ITarget> DependsOn
        {
            get
            {
                return new List<ITarget>
                {
                    new BuildRelease(),
                    new RunTests()
                };
            }
        }

        public Boolean Execute(TargetExecutionContext context)
        {
            return true;
        }
    }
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
                Project = Path.Combine(solutionDirectory, @"DotNetBuild.sln"),
                Target = "Rebuild",
                Parameters = "Configuration=Release"
            };

            return msBuildTask.Execute();
        }
    }
	```
	
	```C#
	public class RunTests : ITarget
    {
        public String Description
        {
            get { return "Run tests"; }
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
            var xunitExe = context.ConfigurationSettings.Get<String>("PathToXUnitRunnerExe");
            var xunitTask = new XunitTask
            {
                XunitExe = Path.Combine(solutionDirectory, xunitExe),
                Assembly = Path.Combine(solutionDirectory, @"DotNetBuild.Tests\bin\Release\DotNetBuild.Tests.dll")
            };

            return xunitTask.Execute();
        }
    }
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
	
    For more detailed information about how to write these scripts, read the [DotNetBuild precompiled .NET assembly documentation](https://github.com/stevenlauwers22/DotNetBuild/wiki/DotNetBuild-Precompiled-.NET-assembly-interface).
	
    For a more elaborate example, take a look at the [non fluent DotNetBuild script as a precompiled .NET assembly](https://github.com/stevenlauwers22/DotNetBuild/blob/master/DotNetBuild.Build.Assembly.NonFluent/Configurator.cs) for DotNetBuild itself.

6. Before you can run your script you need to compile it, right click your build assembly and select 'Build' or 'Rebuild'

	You also need to exclude the build assembly itself from the solution's build process. This is very important, if you don't do this you'll get an exception when running the build assembly.
	Right click your solution and select 'Properties'. You'll get the dialog below. Make sure to select 'All configurations' and uncheck the 'Build' checkbox next to your build assembly.
	Because you excluded the build assembly from the solution's build process, you will have to explicitly rebuild the buid assembly yourselve after every change you make. You can do this by right clicking your build assembly and selecting 'Build' or 'Rebuild'.
	
	![](https://raw.githubusercontent.com/wiki/stevenlauwers22/DotNetBuild/Images/Solution%20properties.png)
	
7. Your DotNetBuild script is finished, all you have to do now is run it. You should be able to execute the following command from the root of your solution.

    > .\packages\DotNetBuild.Runner.Assembly.1.0.0\tools\net45\DotNetBuild.Runner.Assembly.exe assembly:.\Build\bin\Debug\Build.dll target:ci configuration:defaultConfig