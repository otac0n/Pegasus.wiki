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

## How do I include custom methods into the generated parser?

You have two options: partial classes or the `@members` setting.  The `@members` setting would be used like so:

    @members
    {
        private bool IsCharAwesome(string c)
        {
            return c == "a";
        }
    }

    someRule = c:. &{ this.IsCharAwesome(c) }
