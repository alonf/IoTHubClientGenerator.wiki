# IoT Hub Client C# Code Generator

Using the IoT Hub Client code generator is probably the fastest and easiest way to build a C# based Azure IoT device. I started this project as a demo for a lecture I delivered at the .NET conf 2020 local event in Israel, and I realized that this could be more than just a Demo. I decided to add more features and provide a complete solution for those who need to build a C# based IoT device, whether it is a real device or a simulation one.

This could be the first C# code generator project among many Azure client libraries!

The main benefit of using this library and tool is to save writing boilerplate code. Usually, when you start an IoT Hub client code, you copy an example and change it to your needs. Utilizing this library, you can focus only on your specific code to fulfill your specific tasks.

The easiest way to learn how to use the code generation tool is to try it. The following section demonstrates that. I encourage you to start Visual Studio or JetBrain Rider and ride with me.

1. Make sure you have the latest version of Visual Studio or JetBrain Rider.
2. Start a new project, choose a .NET Core console application. You should give it a name.

![Create new project](https://github.com/alonf/IoTHubClientGenerator/blob/master/Wiki/Images/CreateNewProject.png?raw=true)

![Configure your new project](https://github.com/alonf/IoTHubClientGenerator/blob/master/Wiki/Images/ConfigureYourProject.png?raw=true)

1. Once you have Visual Studio with the standard console app, right-click on the dependency tree item in the Solution Explorer, and choose &quot;Manage Nuget Packages…&quot;
2. Browse for AzureIoTHubClientGenerator and install it:

![Manage NuGet Packages...](https://github.com/alonf/IoTHubClientGenerator/blob/master/Wiki/Images/ManageNugetPackages.png?raw=true)

1. Change the name of the class from Program to ```IoTDemo``` and decorate the class with the ```[IoTHub]``` attribute
  1. Add ```using IoTHubClientGeneratorSDK;```
  2. Make the ```IoTDemo``` class a ```partial``` class
2. Go to the Azure Portal, Create an IoT Hub and a Device and copy the primary connection string of that device
  1. For more information, read: [https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-csharp-csharp-device-management-get-started](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-csharp-csharp-device-management-get-started)
3. Right-click on the EasyIoTHubClient project in the Solution Explorer and choose &quot;Properties&quot;
  1. Go to the Debug section and add an environment variable:
    1. Name: ConnectionString
    2. Value: paste the primary key

![Edit environment variables](https://github.com/alonf/IoTHubClientGenerator/blob/master/Wiki/Images/EditEnvironmentVariables.png?raw=true)

1. Delete the ```Console.WriteLine``` line


2. Add: ```using System.Threading.Tasks;```


3. Make Main, an async method:
```static async Task Main(string[] args)```


4. Add the following lines: to the ```IoTDemo``` class at the beginning:

```[Reported("BatteryLevel")]```

```private string _batteryLevel;```

1. Add to Main the following lines:

```var iotDemo = new IoTDemo();
await iotDemo.InitIoTHubClientAsync();
iotDemo.BatteryLevel = "100%";```

1. The program should look like this:

```using System;
using System.Threading.Tasks;
using IoTHubClientGeneratorSDK;

namespace EasyIoTHubClient
{
    [IoTHub]
    partial class IoTDemo
    {
        [Reported("BatteryLevel")]
        private string _batteryLevel;

        static async Task Main(string[] args)
        {
            var iotDemo = new IoTDemo();
            await iotDemo.InitIoTHubClientAsync();
            iotDemo.BatteryLevel = "100%";
        }
    }
}```

1. Let&#39;s try the program.
2. After executing the code, go to the Azure Portal and see the device twin. Can you see the Battery Level Property?

![Device Twin](https://github.com/alonf/IoTHubClientGenerator/blob/master/Wiki/Images/DeviceTwinBatteryLevel.png?raw=true)

  1.
  2.