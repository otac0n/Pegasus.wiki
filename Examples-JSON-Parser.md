This example parses JSON formatted text strictly according to the spec.

```
// Based on the spec from https://www.json.org/
@using System.Linq;

any <object> = _ v:value _ EOF { v }

value <object>
    = string
    / number
    / obj
    / array
    / "true" { true }
    / "false" { false }
    / "null" { null }

obj <object> = "{" _ values:keyValuePair<0,,_ "," _> _ ("}" / #ERROR{ "Expected '}'" }) {
    values.ToDictionary(v => v.Key, v => v.Value)
}

keyValuePair <KeyValuePair<string, object>> = key:string _ ":" _ value:value {
    new KeyValuePair<string, object>(key, value)
}

array <IList<object>> = "[" _ values:value<0,,_ "," _> _ ("]" / #ERROR{ "Expected ']'" }) {
    values
}

string = "\"" chars:unicode* ("\"" / #ERROR{ "Expected '\"'" }) {
    string.Concat(chars)
}

unicode
    = c:. !{c == "\\" || c == "\"" || char.IsControl(c[0])} { c }
    / "\\" c:(
        e:["\/\\] { e } /
        "b" { "\b" } /
        "f" { "\f" } /
        "n" { "\n" } /
        "r" { "\r" } /
        "t" { "\t" } /
        "u" digits:("" [0-9A-F]i<4>) { ((char)Convert.ToInt32(digits, 16)).ToString() }
    ) { c }

number <object> = digits:("-"? ("0" / [1-9] [0-9]*) ("." [0-9]+)? ("e"i [-+]? [0-9]+)?) {
    double.Parse(digits)
}

_ -memoize = "" [ \t\r\n]*

EOF = !. / c:. #ERROR{ "Unexpected '" + c + "'" }
```
