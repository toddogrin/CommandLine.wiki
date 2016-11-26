# CommandLine User's Guide #

This user's guide will explain generally how to get started with CommandLine, and offer a variety of recipes for different command line processing scenarios.

# General Pattern #

The general usage pattern for CommandLine goes like this.

1. Create a new C# class derived from AbstractCommandLine.
2. Add properties for each command line option you want you application to support.
3. Use your new class in your Main() function to access command line arguments.

# First Look #

Here is how a CommandLine class might look for a network client application:

    public class MyNetworkClientCommandLine : AbstractCommandLine {

        [CommandLineOption("Host to connect to", true)]
        public string Host { get; protected set; }

        [CommandLineOption("Port to connect to", false, 'p', 'port', "8899")]
        public short Port { get; protected set; }

        [CommandLineOption("Timeout (in milliseconds)", false, 't', 'timeout', "60000")]
        public long TimeoutMs { get; protected set; }

        [CommandLineOption("Verbose logging", false, 'v', 'verbose', "false")]
        public bool Verbose { get; protected set; }

        public MyNetworkClientCommandLine(String[] args) : base(args) { }

        public MyNetworkClientCommandLine(String[] args, TextWriter writer)
        : base(args, writer) { }
    }

This class parses and represents a command line with:

* A host name (required)
* A port number (optional, defaults to 8899)
* A timeout in milliseconds (optional, defaults to 60000 or 1 minute)
* A flag for verbose logging (optional, defaults to non-verbose logging)

The Main() method of the network client application can use MyNetworkClientCommandLine to easily obtain and reference the properties provided on the command line.

    public static void Main(string[] args) {

        MyNetworkClientCommandLine options = new MyNetworkClientCommandLine(args);
        Console.WriteLine("Connecting to host " + options.Host + " on port " + options.Port + "...");

        /* ... network client application code goes here ... */
    }

That's pretty much it. That's all the code! You can now issue commands to your application like:

    MyNetworkClient.exe foo.bar.com
    MyNetworkClient.exe -v -p 5566 -t 120000 foo.bar.com
    MyNetworkClient.exe -p 5566 foo.bar.com
    MyNetworkClient.exe -?

More importantly, it's very easy to add, remove, or change command line arguments. Just change your class!

# Supported Data Types #

CommandLine supports only a subset of C#/.Net data types. Bound properties must be one of the following types:

* byte
* short
* int
* long
* ushort
* uint
* ulong
* float
* double
* bool
* string

Lists of values or other aggregates can be provided as strings and parsed specifically.

# Symbols #

Note that each CommandLineOption attribute expects a short symbol (character) and a long symbol (string). These symbols are interpreted as the same thing. For example, the CommandLineOption from the First Look section above:

        [CommandLineOption("Port to connect to", false, 'p', 'port', "8899")]
        public short Port { get; protected set; }

...would bind 5577 to the "Port" property for either of these command lines:

    MyApp.exe -p 5577
    MyApp.exe -port 5577

# Recipes #

Here are some recipes for common command line argument scenarios.

## Target Argument ##

A target argument is typically the focus of a command, is not prefixed by any symbol, and is typically the last argument in a command line.  For example

    cd /tmp

In this case, "cd" is the command and "/tmp" is the target argument.

Target arguments can be implemented using CommandLine like so:

    public class MyCommandLine : AbstractCommandLine {

        [CommandLineOption("a target string", true)]
        public string TargetString { get; protected set; }

        /* ... constructors ... */
    }

Target arguments have a description, may be optional, and may have default values.

Target arguments have a special restriction: there may be only one per CommandLine. If you have more than one target argument, an exception will be thrown.


## Flag Arguments ##

Flag arguments are boolean values whose trueness or falseness is defined by their presence in the command line, or their absence, respectively.  For example:

    ls -l

In this case, "ls" is the command, and "-l" is a flag. The behavior of "ls" changes based on the presence or absence of "-l".

Any bool type property annotated by the CommandLineOption attribute is considered a flag argument. Here's an example:

    public class MyCommandLine : AbstractCommandLine {

        [CommandLineOption("a flag", true, 'd', 'doSomething')]
        public bool DoSomething { get; protected set; }

        /* ... constructors ... */
    }

You can have as many flag arguments as you like, but flag arguments must be provided individually, each with their own preceding "-" character.

## Keyed Arguments ##

Keyed arguments have both a key and a value. For example:

    MyApp.exe -d c:\Temp file.txt

The "-d" argument is a keyed argument with a value of "c:\Temp" and "file.txt" is the target argument.

The CommandLine class to parse this command line would look like this:

    public class MyCommandLine : AbstractCommandLine {

        [CommandLineOption("a directory", true, 'd', 'directory')]
        public string Directory { get; protected set; }

        [CommandLineOption("a file", true)]
        public string FileName { get; protected set; }

        /* ... constructors ... */
    }

You can have as many keyed arguments as you like and they may be required or optional. If optional, you may specify a default value.

## Required vs. Optional Arguments ##

Target and keyed arguments may be required or optional (flags are sort of optional by necessity). Here is a class with two keyed arguments, one optional and one required:

    public class MyCommandLine : AbstractCommandLine {

        [CommandLineOption("file A", false, 'a', 'fileA')]
        public string FileA { get; protected set; }

        [CommandLineOption("file B", true, 'b', 'fileB')]
        public string FileB { get; protected set; }

        /* ... constructors ... */
    }

The argument "a" (or "fileA") is optional, while the argument "b" or ("fileB") is required.

If a required argument is not provided, the associated CommandLineOption will appear in the MissingRequiredCommandLine property of the class you implemented. If using required arguments, be sure to check this list to ensure all required arguments were provided before allowing your application to proceed.

## Default Argument Values ##

You may specify default values for optional arguments like so:

    public class MyCommandLine : AbstractCommandLine {

        [CommandLineOption("port number", false, 'p', 'port', "1234")]
        public int Port { get; protected set; }

        /* ... constructors ... */
    }

In this case, if the "p" (or "port") argument is not present on the command line, the default port of "1234" will be assigned to the "Port" property of your class.

Note that default values are always expressed as strings in the CommandLineOption attribute, and are transformed to the proper data type like the other incoming arguments.

## Quoted Argument Values ##

Sometimes arguments must contain spaces, but spaces are a command line argument delimiter. This problem is normally solved by using quoted values.  For example:

    MyApp.exe -d "c:\Program Files\MyApp\Data\file.txt"

CommandLine will parse quoted strings and assign them to their properties appropriately.

Also note if a keyed argument's value starts with a "-" character, it must be quoted or else it will be interpreted as another argument entirely. For example:

    MyApp.exe -f "-value"

## Custom Argument Validation ##

What if you want to validate the incoming values before using them? You can do this by writing a custom setter that throws an Exception if the bound value isn't valid. For example:

    public class MyCommandLine : AbstractCommandLine {

        private string stringValue;

        [CommandLineOption("string value", true)]
        public string StringValue {
            get { return this.stringValue; }
            set {
                if (value.Length > 16) {
                    throw new Exception("The string value is too long (max 16).");
                }
                this.stringValue = value;
            }
        }

        /* ... constructors ... */
    }

The custom setter above will reject any bound value that is over 16 characters. This Exception will be surfaced to your Main application wrapped in a TargetInvocationException. You can access the BaseException to get the Message and give it to your user as an explanation.

## Printing Usage ##

To print usage, simply instantiate your class and call PrintUsage() from your Main() method.

    public static void Main(string[] args) {
        MyCommandLine options = new MyCommandLine(args);
        options.PrintUsage(Console.Out);
    }

PrintUsage will use the information stored in the CommandLineOption attributes in your class to compose a useful usage message describing the command line options your application supports.

Note that the "-?" argument is reserved for printing usage. If "-?" is found, then the usage message will be automatically printed to the given TextWriter or to Console.Out, by default. In Main(), you can check the DoPrintUsage property on your class to determine if the incoming command line was a request for printing usage, and, if desired, end your application.

Your class can also override the PreUsageMessage and/or PostUsageMessage properties. The text you return from these properties will appear before or after the generated usage list, respectively. 

## Missing Required Values ##

If any required command line options are missing, the missing arguments will be printed to the TextWriter provided at construction time, or to Console.Out (by default).

You can consult the HasMissingRequiredCommandLineOptions property in Main() to determine if there are missing arguments, and halt your application if necessary.

## Integration With Main() ##

A more fully implemented Main() might look like this:

    public static void Main(string[] args) {
        MyAppCommandLine options = new MyAppCommandLine(args);
        if (options.DoPrintUsage || options.HasMissingRequiredCommandLineOptions) {
            Environment.Exit(0);
        } 
        /* ... continue execution ... */
    }

This implementation would load the options and end the application if any missing required arguments were detected, or if the app was invoked to print the usage message.