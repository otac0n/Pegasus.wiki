# Installing

The easiest way to get a copy of Pegasus is to install the [Pegasus NuGet package](http://nuget.org/packages/Pegasus) in Visual Studio.

    PM> Install-Package Pegasus

# Setting Up Your Project

Once you have the package installed, files in your project marked as 'PegGrammar' in the properties window will be compiled to their respective `.peg.cs` parser classes during each build.  These parser classes will be automatically included in compilation, so there is no need to include the `.peg.cs` files yourself.

To mark a file as a 'PegGrammar' simple select the file in the solution explorer, hit F4 (to bring up the properties window), and choose 'PegGrammar' from the 'Build Action' drop-down.

# Examples

**Math.peg**: A mathematic expression evaluator.  Enhanced to ignore whitespace, report errors, and memoize where needed.

    @namespace PegExamples
    @classname MathExpressionParser
    @using Pegasus.Common

    start
      = value:additive EOF { value }

    additive <decimal>
      = left:multiplicative add right:additive { left + right }
      / left:multiplicative sub right:additive { left - right }
      / multiplicative

    multiplicative <decimal> -memoize
      = left:primary mul right:multiplicative { left * right }
      / left:primary div right:multiplicative { left / right }
      / primary

    primary <decimal> -memoize
      = decimal
      / lParen additive:additive rParen { additive }

    add =    "+" __ { "+" }
    sub =    "-" __ { "-" }
    mul =    "*" __ { "*" }
    div =    "/" __ { "/" }
    lParen = "(" __ { "(" }
    rParen = ")" __ { ")" }

    decimal <decimal>
      = value:([0-9]+ ("." [0-9]+)?) __ { decimal.Parse(value) }

    __ = [ \t\r\n]*

    EOF
      = !.
      / unexpected:. #ERROR{ "Unexpected character '" + unexpected + "'." }
