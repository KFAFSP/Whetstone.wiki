Whetstone is a .NET Library written in C# for the .NET 4.6 / .NET Core 2.0 frameworks that aims to provide reliable extensions and alternatives to built-in types while remaining mostly compatible to established interfaces.

## Philosophy

### Explicit

>Any interface defined in Whetstone clearly defines it's responsibilities and contracts fitted to the specific task, allowing the maximum amount of variance possible without causing ambiguity.

#### 1. Leverage explicit typing and constructs where possible / feasible.

 Avoid:
 ```c#
 void FillRect(int ALeft, int ATop, int AWidth, int AHeight, Color AColor);
 ```
 Prefer:
 ```c#
 void FillRect(Rectangle ARect, Color AColor);
 ```

#### 2. Eliminate as many unnecessary arguments from functions as possible by turning them into states if the use case allows.

 Avoid:
 ```c#
 void Write(decimal AObject, INumberFormatter AFormatter);
 ```
 Prefer:
 ```c#
 INumberFormatter NumberFormatter { get; set; }
 void Write(decimal AObject);
 ```

#### 3. Limit _interfaces_ to guaranteed functionality where possible in favour of "optional" implementations.

 Avoid:
 ```c#
 interface IStream
 {
 	int Read(byte[] ABuffer, int AOffset, int ACount);
 	int Write(byte[] ABuffer, int AOffset, int ACount);
 }
 ```
 Prefer:
 ```c#
 interface IStream { ... }
 
 interface IReadable : IStream
 {
 	int Read(byte[] ABuffer, int AOffset, int ACount);
 }
 
 interface IWriteable : IStream
 {
 	int Write(byte[] ABuffer, int AOffset, int ACount);
 }
 ```

#### 4. Use well-known concepts to express contracts and stick to centralized approaches in these cases.

 Avoid:
 ```c#
 void Func(object AObject, int AParam)
 {
 	if (AObject == null)
 		throw new ArgumentNullException(
 			"non conformant name",
 			"non conformant message");
 
 	Console.WriteLine("{0} {1}", AObject, AParam);
 }
 ```
 Prefer:
 ```c#
 [ContractAttribute("AObject: null => halt")]
 void Func([NotNull] object AObject, int AParam)
 {
 	Require.NotNull(AObject, nameof(AObject));
 	// *snip*
 }
 ```

#### 5. Have minimal interfaces and ship derivable methods using extensions and / or wrappers.

 Avoid:
 ```c#
 interface IProvider<T>
 {
 	T Get(int AId);
 	T GetOrSetDefault(int AId, T ADefault = default(T));
 	
 	void Set(int AId, T AValue);
 }
 ```
 Prefer:
 ```c#
 interface IProvider<T>
 {
 	Optional<T> Get(int AId);
 	void Set(int AId, T AValue);
 }
 
 static class ProviderExtensions
 {
 	public static T GetOrSetDefault<T>(this IProvider<T> AProvider, int AId, T ADefault = default(T))
 	{ }
 }
 ```

### Tolerant

>Extensive call-site (pre- and post-) checking, exceptions and other extraordinary control flow are to be avoided in favour of interfaces with as few possible handling paths as possible.

#### 1. Only perform argument validation when necessary; delegating to a fail-fast methods reduces duplication.

 Avoid:
 ```c#
 void Do(int[] AArray, int AOffset, int ALength)
 {
 	if (AArray == null)
 		throw new ArgumentNullException();
 	if (AOffset < 0 || AOffset >= AArray.Length)
 		throw new ArgumentOutOfRangeException();
 	if (ALength < 0)
 		throw new ArgumentException();
 	if (AOffset + ALength > AArray.Length)
 		throw new ArgumentException();
 	if (ALength > FArray.Length)
 		throw new ArgumentException();
 
 	Array.Copy(AArray, AOffset, FArray, 0, ALength);
 }			 
 ```
 Prefer:
 ```c#
 void Do(int[] AArray, int AOffset, int ALength)
 {
 	// Array.Copy ensures all that by definition.
 	Array.Copy(AArray, AOffset, FArray, 0, ALength);
 }
 ```

#### 2. Use return value semantics; i.e. prefer `Optional<T>` instead of errors where expected.

 Avoid:
 ```c#
 string Get(int AId)
 {
 	if (!Contains(AId))
 		throw new KeyNotFoundException();
 
 	return FMap[AId];
 }
 ```
 Prefer:
 ```c#
 Optional<string> Get(int AId)
 {
 	if (!Contains(AId))
 		return Optional.Absent<string>();
 
 	return FMap[AId];
 }
 ```

#### 3. Provide intolerant variants to be in contexts where the application sematically requires them.

 Instead of:
 ```c#
 interface IIndexed<T>
 {
 	Optional<T> Get(int AIndex);
 
 	Optional<T> this[int Aindex] { get; } 
 }
 ```
 Avoid the duplication and add convenienve for fluent usage by using:
 ```c#
 interface IIndexed<T>
 {
 	Optional<T> Get(int AIndex);
 
 	// Cannot be implemented as an extension!
 	// Use as a shorthand for Get(AIndex).Value throwing an error if not present.
 	// Allows the user to assume in safe context instead of checking.
 	T this[int AIndex] { get; }
 }
 ```
 (The same applies to i.e. the implicit casts of `Optional<T>`.)

### Reliable

>For any mechanism provided by Whetstone there exists a completely defined behaviour, including contracts and exceptions, which is independent of implementation. The shadowing of underlying behaviour in preference of compliant behaviour outweighs performance considerations.

See the Explicit.4 section for an example of allowed exceptions.

If a method has multiple points of failure, the responsibility for the error is not clearly assignable or other non-pure work is executed before the failue, always provide seperate checks.

### Complete

>For any problem modeled in Whetstone the library either provides a complete ecosystem of all required parts, or remains compatible and extends open existing interfaces of .NET that are compliant with the Library design.

#### 1. Compliant existing types are fine to use, but prefer own implementation if deviations violate previous rules.

 Avoid:
 ```c#
 class MyReadOnlyCollection<T> : System.Collections.Generic.ICollection<T>
 { }
 ```
 Prefer:
 ```c#
 class MyReadOnlyCollection<T> : Whetstone.Collections.ICollection<T>
 { }
 ```

#### 2. Avoid breaking extremely common patterns in C# development by introducing incompatible interfaces when not necessary.

 Avoid:
 ```c#
 class MyCollection<T> : IIterable<T>
 { }

 var coll = new MyCollection<int>();
 var sum = Iterable.Accumulate(coll, 0, (X, Y) => X + Y);
 ```
 Prefer:
 ```c#
 class MyCollection<T> : IEnumerable<T>
 { }

 var coll = new MyCollection<T>();
 var sum = coll.Sum();
 ```

## Style guidelines

### Naming scheme

Language element | Rules
---: | :---
Class 			| `UpperCamelCase`
Struct 			| `UpperCamelCase`
Enum			| `UpperCamelCase`
Interface		| `IUpperCamelCase`
Namespace 		| `UpperCamelCase`
___ | ___
Static fields 		| `_FUpperCamelCase` or ´UpperCamelCase´
Constants		| `C_UpperCamelCase` or `UpperCamelCase`
Instance fields		| `FUpperCamelCase`
___ | ___
Method parameters 	| `AUpperCamelCase`
Method names 		| `UpperCamelCase`
___ | ___
Property names		| `UpperCamelCase`
___ | ___
Local variables		| (type prefixed) `lowerCamelCase`
Lambda arguments	| `UPPER_CASE` or `AUpperCamelCase`

Type annotations are preffered but context dependent. Use to illustrate the required / intended constraints for that type, i.e. the minimum required numerical constraints or the desired access.

Type | prefix
---: | :---
integral numbers	| `i` (restrict with `8`, `16`, `32` or `64`)
natural numbers		| `n` (restrict with `8`, `16`, `32` or `64`)
real numbers		| `r` (optionally use `f`, `d`, `m`)
___ | ___
**`bool`**		| `b`
**`char`**		| `c`
**`string`**		| `s`
**`object`**		| `o`
___ | ___
`T`			| `t`
`T[]`			| `a` concatenated with the prefix for `T`
___ | ___
Concrete type		| "Initials" in lower-case
`IList`			| `il`
`IConfigProvider`	| `icp`
`MyCustomHandler`	| `mch`

On collisions with basic type prefixes, either prefer a less-general prefix or tolerate if usage makes this evident.

### Formatting

* Curly braces are placed strictly on the new lines, except empty braces which can stay together.
* Expression bodies are preffered for properties, and permissible for short methods.
* Parameters (definition and call) can be wrapped, but only with one parameter per line and indentation.
* A line width of 150 characters shall not be exceeded.

### Documentation

### Other

* Usage of var is permitted, as long as a type requirement is prefixed to the variable name.
* Refer to CRT types using their **keyword** instead of their box type (always).
* **`this`** and static type qualifiers are optional.

