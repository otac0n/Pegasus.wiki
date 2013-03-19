## How do I embed complex logic in a code expression?

You do so by wrapping the body in an extra set of curly braces.

    result
        = char:. {{
            switch (@char)
            {
                default:
                    return string.Empty;
            }
        }}
