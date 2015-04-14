# Configuration helper
Its an easy-to-read helper to read configuration files (web.config, app.config). It has three methods to read configurations: standard appSettings section, custom NameValue sections, external key files.

## AppSettings
Contains custom application settings. This is a predefined configuration section provided by the .NET Framework (see <https://msdn.microsoft.com/en-us/library/aa903313(v=vs.71).aspx>).
### Writing the config
```xml
<configuration>
    <appSettings>
    	<add key="MyKeyTest" value="12" />
  	</appSettings>
</configuration>
```
### Usage
```c#
// Loads the configuration
DefaultConfiguration.LoadConfiguration().LoadAppSettings();

// DefaultConfiguration.AppSettings is a Dictionary with all keys and values as strings
Dictionary<string, string> appSettings = DefaultConfiguration.AppSettings;

// The method GetAppSettingsValue returns a typed value of the key
int appSettingsValueTyped = DefaultConfiguration.GetAppSettingsValue<int>("MyKeyTest");
Console.WriteLine("MyKeyTest from AppSettings Parsing: " + appSettingsValueTyped);
```

## Custom NameValue Sections
These custom sections define settings for custom configuration sections like AppSettings that use the NameValueSectionHandler or DictionarySectionHandler classes. See <https://msdn.microsoft.com/en-us/library/aa903356(v=vs.71).aspx>.

In the end, both of them will end in a dictionary in the DefaultConfiguration class
### Writing the config
Custom sections need to be declared in the configSections tag as follows:
```xml
<configuration>
  <configSections>
    <!-- Section declaration as a NameValueCollection -->
	<section name="section-A" type="System.Configuration.NameValueSectionHandler, System, Version=1.0.5000.0,Culture=neutral, PublicKeyToken=b77a5c561934e089" />
<!-- Section declaration as a Dictionary-->
	<section name="section-B" type="System.Configuration.NameValueSectionHandler, System, Version=1.0.5000.0,Culture=neutral, PublicKeyToken=b77a5c561934e089" />
  </configSections>
  
  <section-A>
    <add key="MyKeyTestA" value="true" />
  </section-A>
  
  <section-B>
    <add key="MyKeyTestB" value="55.33" />
  </section-B>
</configuration>
```
### Usage
```c#
// Loads all specified sections
DefaultConfiguration.LoadConfiguration().LoadSections("section-A", "section-B");

// DefaultConfiguration.Sections Dictionary with all sections with their keys and values as string
Dictionary<string, string> sectionA = DefaultConfiguration.Sections["section-A"];
Dictionary<string, string> sectionB = DefaultConfiguration.Sections["section-B"];

// The method will return the value of the key as bool
bool sectionAValue = DefaultConfiguration.GetSectionValue<bool>("section-A", "MyKeyTestA");
Console.WriteLine("MyKeyTestA from Section A: " + sectionAValue);

// The method will return the value of the key as decimal
decimal sectionBValue = DefaultConfiguration.GetSectionValue<decimal>("section-B", "MyKeyTestB");
Console.WriteLine("MyKeyTestB from Section B: " + sectionBValue);
```
## Keys File
It's an external file where the values are encrypted with a Master Password. Its useful for those cases where you don't want to write sensitive data in the config file.
When loading the file, all unencrypted values will be encrypted and can be accessible from the DefaultConfiguration class

### Creating the keys file
```
# A simple comment line

# Property keys can only be alphanumeric, '-' or '.'
# Property values can be anything
property1=my-password
my-secret-token=123456789
MyProject.MyPass=superPassword123

# On load, invalid lines will informed and a ConfigurationErrorsException will be raised
#invalid%key=1233456789
```

### Usage

```c#
// Loads the specified keys file
DefaultConfiguration.LoadConfiguration().LoadKeyFile(@"C:\path\to\file");

// Loads the specified key file from %APPDATA%\folder\my-file
DefaultConfiguration.LoadConfiguration().LoadKeyFileFromAppData(@"folder\my-file.key"); 

// DefaultConfiguration.KeysFile is a Dictionary with all keys and values as strings
string value1 = DefaultConfiguration.KeysFile["my-secret-token"];
    
// Gets the value of the key as int
int value2 = DefaultConfiguration.GetKeysFileValue<int>("my-secret-token")
```

## Keeping things in order
A nice way to keep all the configuration ordered is to write a wrapper like MyConfiguration and add all your settings there.

### Sample custom configuration
```c#
public class MyConfiguration
{
	// AppSettings
	public static int AppSettings_MyKeyTest { get { return DefaultConfiguration.GetAppSettingsValue<int>("MyKeyTest", 100); } }

	// Sections
	public static bool SectionA_MyKeyTest { get { return DefaultConfiguration.GetSectionValue<bool>("section-A", "MyKeyTestA", false); } }
	public static decimal SectionB_MyKeyTest { get { return DefaultConfiguration.GetSectionValue<decimal>("section-B", "MyKeyTestB", 100); } }

	// KeysFile
    public static int KeysFile_Token { get { return DefaultConfiguration.GetKeysFileValue<int>("my-secret-token", 0); } }
}

```
### Usage

```c#
Console.WriteLine("Getting data from MyConfiguration: ");
Console.WriteLine("AppSettings_MyKeyTest: " + MyConfiguration.AppSettings_MyKeyTest);
Console.WriteLine("SectionA_MyKeyTest: " + MyConfiguration.SectionA_MyKeyTest);
Console.WriteLine("SectionB_MyKeyTest: " + MyConfiguration.SectionB_MyKeyTest);
Console.WriteLine("KeysFile_Token: " + MyConfiguration.KeysFile_Token);
```