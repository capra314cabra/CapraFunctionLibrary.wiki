# CapraFunctionLibrary
Welcome to CapraFunctionLibrary wiki !

[Go to Home For Japanese](https://github.com/capra314cabra/CapraFunctionLibrary/wiki/%E3%83%9B%E3%83%BC%E3%83%A0)

This library is a collection of useful functions.
By using this library, you can do class passing by value etc. in C#.

## Description
List of functions of this library
* `class CprSystem` Passing by value of class, fusion of conditional branch and exception etc.
* `struct CprPoint` Express the coordinates.
* `class CprConsole` Clear console, wait animation on console etc.
* `delegate T CmdFunc<T>(string[] str);` Express command with delegate.
There are various other functions as well.

## Demo
``` C#
// Use namespace 'Cpr314Lib'
using Cpr314Lib;
using Cpr314Lib.ConsoleApp;

using System;

public class Example
{
   public static void Main(string[] args)
   {
      Action a = () => (HeavyWork());

      // You can use CprConsole.Wait () to display console animation during processing.
      CprConsole.Wait(a);

　　　 MyClass m = new MyClass();

      // You can use CprSystem.PassByValueInClass() to create deep copy. 
      var copy = CprSystem.PassByValueInClass(m);
   }
}
```

## Requirement
This library depends on `System.Drawing`.

## Usage
This library has a lot of functions.  
[Click here for details]()  
I will introduce some of its functions.  
### Passing classes by value in C#
```C#
// DeepCopy
var copy = CapraSystem.PassByValueInClass(MyClass t);
```
It is possible with one function.

## Install
1. Go to https://github.com/capra314cabra/CapraFunctionLibrary/releases
2. You can download the latest version.

## Contribution
1. Fork it
2. Create your feature branch (git checkout -b my-new-feature)
3. Commit your changes (git commit -am 'Add some feature')
4. Push to the branch (git push origin my-new-feature)
5. Create new Pull Request

## Author
[capra314cabra](https://github.com/capra314cabra)