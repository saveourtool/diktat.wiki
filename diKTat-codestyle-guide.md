
| Chapter                | Content                                                         |
| -------------------    | ------------------------------------------------------------ |
| [0 Intro](#c0.1)       | [Purpose](#c0.1), [General principles](#c0.2), [Terminology](#c0.3), [Scope](#c0.4), [Exception](#c0.5) |
| [1 Naming](#c1)        | [Identifiers](#c1.1), [Package naming](#c1.2), [Classes/enumeration/interfaces](#c1.3), [Functions](#c1.4), [Constants](#c1.5), [Variables](#c1.6) |
| [2 Comments](#c2)      | [Kdoc](#c2.1), [File-level](#c2.2), [Functions](#c2.3), [Style of comments](#c2.4) |


 # <a name="c0"></a> Foreword

 ## <a name="c0.1"></a>Purpose of this document   

When you want to call your code "good" you always think that this code is 
  1) simple
  2) maintainable
  3) reliable
  4) testable
  5) efficient
  6) portable
  7) reusable
  
 Programming is a creative job. 
 This specification is used as a guide for software developers to grow up good programming habits and to help developers to 
 write consistent, easy-to-read, high-quality code, so it will improve product competitiveness software development efficiency.

## <a name="c0.2"></a> General principles

Even being very modern and advanced programming language, but absolutely as the same as with other languages，Kotlin follow general principles:

1. Clarity first. Clarity is a necessary feature of programs that are easy to maintain and refactor.

2. Simplicity is great and beautiful. Such simple code  is easy to understand and easy to implement.

3. Consistency. Unification is great when people that work in the same team and do the same project have same style habbits.
In this case it is much easier to change, review and understand code of your teammate.  

In addition while programming on Kotlin need to pay attention on the following aspects:

1.Try to write clean and simple Kotlin code

Kotlin combines two main programming paradigms: functional and object oriented.
Both them are trusted and well known software engineering practices. Kotlin is young language and it stands on the shoulders 
of such mature languages as Java, C++, C#, Scala. That's why Kotlin introduces many features that help to write cleaner, more readable code and reduces annoying code structures. 
For example: type and null safety, extension functions, infix syntax, immutability, val/var differentiation, expression-oriented features, when statements, much easier work with collections,
type autocoversion and other syntactic sugar.

  
2.Follow Kotlin idioms

Kotlin author Andrey Breslav mentioned that Kotlin language is pragmatic and practical, not academic.
Being prgmatic means that you can easily transform the ideas in people's minds into real working software. This programming language is more and more closer to natural languages than it's ancestors.
Kotlin's design principles are [readability, reusability, interoperability, security, tool-friendliness]
 (https://blog.jetbrains.com/kotlin/2018/10/kotlinconf-2018-announcements/).

3.Use Kotlin efficiently

Some features of Kotlin help to write higher performance code: including rich coroutine library, sequences, inline functions/classes, arrays of basic types, tailRec, CallsInPlace of contract, etc.
 ## <a name="c0.3"></a> Terminology   

**Rules**: conventions that should be followed when programming.

**Recommendations**: Conventions that should be considered when programming.

**Explanation**: Provide necessary explanations for this rule / recommendation.

**Example**: Give examples of this rule / suggestion from good and bad aspects.

 The version of Kotlin to which this specification applies, unless otherwise specified, applies to versions 1.3 and above.

## <a name="c0.4"></a>Scope

This specification applies to all software coded in Kotlin language within the company.

## <a name="c0.5"></a>Exception

Whether it is a 'rule' or a 'recommendation', you must understand the reason why it is needed and why it's better for you to use it.
However, there may be exceptions to some rules and recommendations.

Depending on your situation or personal habits in your project you can violate part of these rules.
But remember that one exception leads to many and can completely destroy the consistency of the code. 
There should be very few exceptions to the 'rules'. It is strongly recommended to follow both 'rules' and 'recommendations'. 

When modifying open source code or third-party code, you may not use the existing specifications and follow the style used by open source code or third-party code to save a unified style.

Software based directly on the interface of the Android native operating system interface, such as the Android Framework, remains consistent with the Android style.
