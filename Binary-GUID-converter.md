# Binary GUID converter
## Summary
This transform allows you to convert a binary GUID into a string and vice-versa. 
## Parameters
| Parameter | Description |
| --- | --- |
| Format | Optional. A [.NET GUID format string](https://docs.microsoft.com/en-us/dotnet/api/system.guid.tostring#System_Guid_ToString_System_String_) value to use |
## Input Type
The transform accepts binary and string values as an input. 
## Multiple input values
The transform accepts multiple input values, and processes each of them individually
## Return Type
The transform returns a string value when a binary value is provided, and a binary value when a string value is provided
## Usage

| Input value | Format | Output value |
| --- | --- | --- |
| `<binary value>` | N | 00000000000000000000000000000000 |
| `<binary value>` | D | 00000000-0000-0000-0000-000000000000 |
| `<binary value>` | B | {00000000-0000-0000-0000-000000000000} |
| `<binary value>` | P | (00000000-0000-0000-0000-000000000000) |
| `<binary value>` | X | {0x00000000,0x0000,0x0000,{0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00}} |
| 00000000-0000-0000-0000-000000000000 | | `<binary value>` |

