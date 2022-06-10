# C++ / Profiler

New code written in the C++ Profiler will conform to the [WebKit](https://webkit.org/code-style-guidelines/) style guide except for specific differences documented here.

https://webkit.org/code-style-guidelines/

Appropriate styles have been defined in a `.clang-format` file at root of the solution.

A ReSharper settings file containing C++ details has also been defined at the root of the solution: `NewRelic.Profiler.sln.DotSettings`. This mostly contains naming specifics for C++ and relies on the `.clang-format` file to do most of the settings overrides.

### Namespaces

Compact namespaces are preferred. This deviates from WebKit.

Preferred:
```c++
namespace NewRelic { namespace Profiler { namespace Logger

}}}

OR

namespace NewRelic::Profiler::Logger { ... }

```
# C# / .NET / Managed Agent

~~All of these standards can be imported into Visual Studio using our vssettings file.  Note that the import will only modify your settings for C# and XML and will not impact anything else.~~

1. ~~Download the settings file~~
2. ~~Tools >> Import and Export Settings~~
3. ~~Import selected environment settings~~
4. ~~Yes, save my current settings~~
5. ~~`Browse` then choose the `DotNet-Agent-Code-Standards.vssettings` file and click `Next`~~
6. ~~Click `Finish`~~

~~**Note:** You might see the occasional error around exporting your settings - those are just bugs in Visual Studio so read the messages after import carefully to make sure the import succeeded.~~

## General Practices

### Indentation

For all code languages, we require indentation to be done via 4 spaces. Proper nesting shall be denoted by no more than a single indentation for each level of depth.
This can be changed in the options menu.  To open this options menu, go to: Tools >> Options >> Text Editor >> C# >> Tabs. 

NOTE: As far as XML spacing vs. tabs goes we are hoping to convert all XML docs in the solution to specifically use spaces and not tabs. This is a pretty standard approach in the .NET ecosystem. 

### Types

We **WILL** favor using type aliases over the BCL types. Unless there is an explicit need for using the BCL types.

Instead of:

```cs
string mystring;
Int32 myInt;

//so on
```

Use:

```cs
string mystring;
int myInt;

//so on
```

### Fields

Fields **SHOULD** always be declared and initialized at the top of the class. Keeping fields at the top reduces confusion and improves a developer's ability to quickly understand the code.

Constant fields

```cs
private const string MyConst = "a very important string";
```

Private Static Readonly fields

```cs
private static readonly string[] _myConst = Enum.GetNames(typeof(DatastoreVendor));
```

Readonly fields

```cs
private readonly string _myReadOnly;
```

Static fields

```cs
private static object _myStatic = "";
```
 
Private class level field (camelCase prefixed with an "_")

```cs
private int _myId = 0;
```

Public class level field (PascalCase)

```cs
public int MyId = 0;
```

Generics

We **WILL** use useful names for generic parameters

```cs
//Example
```

LINQ / Lambda statements

```cs
//Example
```


### Local Variables

**Casing**: camelCase

**Initialization**: use the implicit definition keyword "var" when possible

```cs
var myId;
```

### Classes

**Class Naming**

All classes **SHOULD** be written in PascalCase and **SHOULD** be singular. If it is a collection, it **SHOULD** be pluralized. Physical code files **CAN** contain multiple classes (but **SHOULD** be extremely rare) if the classes are tightly coupled. For instance: AClass and TheCollectionOfMetrics.
Simple, basic POCO (Plain CLR object)

```cs
public class ClassTitle
{
	// ...
}
```

**Collection, basic POCO (Plain CLR object)**

```cs
public class ClassTitles
{
	// ...
}
```

**Class Declaration**
All class declarations **SHOULD** have access modifiers. With public declaration

```cs
public class ClassTitle
{
	// ...
}
```

**Class Constructors**

By default, the C# compiler **WILL** give all classes a default constructor. Sometimes the default constructor needs to be "privatized" or constructors need to be overloaded. Something else to note about constructors is any C# POCO that has a public default constructor **CAN** make use of object initializers.

Default constructor using the C# compiler

```cs
public class ClassTitle
{
	// ...
}
```
 
Default constructor coded

```cs
public class ClassTitle
{
	public ClassTitle()
	{
		// ...
	}
}
```

Overloaded

```cs
public class ClassTitle
{
	private string _title = string.Empty;

	public ClassTitle()
	{
		// ...
	}

	public ClassTitle(string title)
	{
		_title = title;
	}
}
```

Object Initializers

```cs
public class ClassTitle
{
	private string _title = string.Empty;
	public string Title {get; set;}

	public ClassTitle()
	{
		// ...
	}
}

var classTitle = new ClassTitle {Title = "MyTitle"}
```


Defaulting or calling another constructor within the same class

```cs
public class ClassTitle
{
	private string _title = string.Empty;

	public ClassTitle() : this("No Title")
	{
		// ...
	}

	public ClassTitle(string title)
	{
		_title = title;
	}
}
```

### Interfaces

**Interface Naming**

All Interfaces **SHOULD** be written in PascalCase name proceeded by the letter `I`. Ideally, if it applies to only one class it could be named after the class that implements it (i.e. class `Animal` could implement an interface named `IAnimal`) otherwise it is ideal to name the interface with the object's type and function in mind such as IDataStore which could be implemented by classes focused with storage operations for SQL, MySQL, MongoDB and so on.

```cs
public interface IAttributeFilter<T> where T : IAttribute
    {
        string MyString;

        IEnumerable<T> FilterAttributes([NotNull] IEnumerable<T> attributes, AttributeDestinations destination);
    }
```

### Fields - Properties - Methods - Events

| Type | Description |
|------------|-------------------------------------------------------------------------------------------------|
| FIELDS | All private, public fields **WILL** be declared at the top of the class just under the declaration. |
| PROPERTIES | All properties **SHOULD** be declared just under any class level field declarations. |
| METHODS | All methods **SHOULD** be declared just under any property declarations. |
| EVENTS | All events **SHOULD** be declared just under any method declarations. |

**Items ordered**

```cs
[Serializable()]
public class TheClass
{
	// FIRST: Fields
	private int _someID = 0;

	// SECOND: Properties
	public int SomeOtherID{ get; set; }

	// Constructor(s) SHOULD be grouped
	public TheClass(){}

	// THIRD: Methods
	public int AddSomeIDToSomeOtherID()
	{
		return SomeOtherID + _someID;
	}

	// FOURTH: Events + Overrides
	[OnSerializing()]
	internal void OnSerializingMethod(StreamingContext context)
	{
		SomeOtherID = 5;
	}
}
```

**Field Use in Classes**

**STYLE ONLY - OPTIONAL** When using a non-private field within the same class as it is encapsulated, the `this` keyword does not need to be used (but can be). When using a field from a derived or base class the `base` keyword **MUST** be used. This will help developers instantly understand where fields are located.

**Non-private, encapsulated field**

Notice there is no `this` keyword specified when the method `SetMyPubilcID` uses `MyPublicID`.  Using the `this` keyword tends to be purely stylistic and will generally throw code coverage rule `ide0003 Name can be simplified`. 

```cs
public class MyClass
{
	public MyClass() {}
   
 	public int MyPublicID = 0;
  
 	private void SetMyPubilcID()
	{
    	  	MyPublicID = 88;
  	}
}
```

While using the `this` keyword can help developers get a better understanding at the scope of fields being used it also has the potential to lead to bad / dangerous design. Consider the following:

```cs
public class MyClass
{
	public MyClass() {}
   
 	public int MyPublicID = 0;
  
 	private void SetMyPubilcID(int MyPublicID)
	{
    	  	this.MyPublicID = MyPublicID;
                ...
  	}
}
```

The code that follows `this.MyPublicID = MyPublicID;` could potentially use the wrong `MyPublicID`. So in this case omitting the `this` keyword might help us come up with a better naming scheme or method design. 

**Field from a derived or base class**

```cs
public class MyBaseClass
{
	public MyBaseClass() {}
	public int MyPublicID = 0;
}

public class MyClass : MyBaseClass
{
	public MyClass() {}
	private void SetMyPubilcID()
	{
		base.MyPublicID = 88;
	}
}
```

### Methods

**Method Naming**

Methods **SHOULD** typically be written in PascalCase, named to reflect how they **SHOULD** be used.

**Correct**

```cs
private List<int?> GetAllUnscopedMetrics(StatsCollection stats)
{
// ...
}
```

**Incorrect**, with the exception that Unit Tests can use snakecase to improve readability. 

```cs
private List<int?> get_all_metrics(StatsCollection stats)
{
// ...
}
```

**Method Parameters**

All parameters **SHOULD** be camelCase, named after their type.

**Correct**

```cs
private int GetMetricByName(string metricName)
{
// ...
}
```

**Incorrect**
```cs
private int GetMetricByName(string MetricName)
{
// ...
}
```

Method declarations with multiple optional boolean parameters **SHOULD** be avoided.

**Example Declaration**

```cs
void CreateWebTransaction(WebTransactionType type, string name, string rootSegmentName, bool mustBeRootTransaction = true, bool allowAutoStackTraces = true, Action onCreate = null);
```

**Confusion**
```cs
// which parameter is 'false'?
agentWrapperApi.CreateWebTransaction(WebTransactionType.WCF, "Windows Communication Foundation", "Windows Communication Foundation", false);
```

Consider the following options to avoid confusion and risk of unintended behavior:

1. Use named parameters in method calls when multiple booleans are present. 
Example: agentWrapperApi.CreateWebTransaction(WebTransactionType.WCF, "Windows Communication Foundation", "Windows Communication Foundation", mustBeRootTransaction: false);
2. Use multiple/overloaded method declarations in lieu of using optional parameters.
3. Pass in an object when multiple (boolean) parameters are required.
4. Refactor so that multiple boolean arguments are not used.


**Method Signatures**

All method signatures **SHOULD** have access modifiers, followed by return type. Proper scoping of the method **MUST** be considered. If the method is only used by this class, assign a private access modifier.

**Correct**

```cs
private int GetMetricByName(string metricName)
{
// ...
}
```

**Incorrect**

```cs
int GetMetricByName(string metricName)
{
// ...
}
```

**Annotations**

~~If your method makes no visible state change then you **SHOULD** mark it with Pure so the static analyzers can provide additional hinting to you.  See [this](http://msdn.microsoft.com/en-us/library/system.diagnostics.contracts.pureattribute.aspx) for more information.~~

Using one or more Annotations on a method (**Annotation** **WILL** appear on the **line before the property** definition)

```cs
[Serializable]
public string ToEncodedAppDataHttpHeader(bool shouldrecordTransactionTrace = false)
{
	if (string.IsNullOrEmpty(TransactionName))
		throw new ArgumentException("TransactionName must be set prior to calling ToEncodedAppDataHttpHeader");
	
	var appDataJson = ToAppDataJsonString();
	Log.DebugFormat("Creating {0} header with data: {1}", AppDataHttpHeader, appDataJson);
	
	return Strings.Base64Encode(appDataJson, EncodingKey);
}
```

### Spacing

**Casts**

While C-Style casts **SHOULD** rarely be used, when necessary do not include any spaces inside the cast or after the cast.

```cs
(Int32)myInt64;
```

### Line Breaks

There **SHOULD** be line breaks between all code blocks

```cs
public string DoSomething()
{
	return Strings.Base64Encode(CrossProcessId, EncodingKey);
}
//Line Break here
public string DoSomethingElse()
{
	return Strings.Base64Encode(CrossProcessId, EncodingKey);
}


```

### NuGet Packages

In order for something to be extracted into or written as a NuGet package it **SHOULD** meet the following requirements:

* **Something that could be released onto NuGet.org**. This means the package doesn't depend on other New Relic things (except perhaps other NuGet packages) and it is well abstracted so it could be beneficial in a number of environments (not ours specifically).
* If you rename your namespace to Foo and don't have any NewRelic using statements, does it still compile?
* **Well abstracted**. The code **SHOULD** be generalized to solve a wide variety of problems, not the specific use case you need at the moment. A new generic collection is well abstracted but a collection that only works on one concrete type is not.
* **Well tested**. Near 100% code coverage is expected and all edge cases **SHOULD** be thought of and tested. All behavior, including exceptions, **SHOULD** be tested against.
* **Fully (re)factored**. It **SHOULD** not be turned into a NuGet package with the comment, "**WILL** come back and refactor this later". The NuGet packages **SHOULD** be a completed products.