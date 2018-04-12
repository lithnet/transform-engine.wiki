# String find and replace
## Summary
This transform allows you to apply simple find-and-replace operations to an incoming string value
## Parameters
| Parameter | Description |
| --- | --- |
| Ignore case | Performs a case-insensitive find |
| Text to find | Specifies the text to match in the incoming value |
| Replacement text | Specifies the value to insert into the string where values matched the value in _text to find_ |
## Input Type
The transform accepts string values as an input. 
## Multiple input values
The transform accepts multiple input values, and processes each of them individually.
## Return Type
The transform returns a string value.
## Usage

| Input value | Text to find | Replacement Text | Output value |
| --- | --- | --- | --- | 
| Lithnet ACMA | ACMA | UMARE | Lithnet UMARE |
| ABC123DEF | DEF | 456 | ABC123456 |
| 000123 | 000 | | 123 |

