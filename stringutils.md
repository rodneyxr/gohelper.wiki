 > [Wiki](Home) ▸ [[API Reference]] ▸ **stringutils**

Operations on string.

<a name="Reverse" href="stringutils#Reverse">#</a> **func Reverse(utf8Str string) string**

Reverse reverses a string but does not preserve combining characters. This function interprets its argument as UTF-8 and ignores bytes that do not form valid UTF-8. The return value is UTF-8.
```
stringutils.Reverse("hello") = "olleh"
```
**Parameters:**  
*  `utf8Str string` - The string to reverse.

**Returns:**  
*  `string` - A new string in the reverse order of *utf8Str*.

<h3 name="ReverseCC">[**func ReverseCC(utf8Str string) string**](#ReverseCC)</h3></a> 

ReverseCC reverses a string while preserving combining characters. Interprets its argument as UTF-8 and ignores bytes that do not form valid UTF-8. The return value is UTF-8. This version of function is about three times slower than Reverse. You should only use this function if you require preservation of combining characters.
```
stringutils.Reverse("as⃝df̅") = "f̅ds⃝a"
```
**Parameters:**  
*  `utf8Str string` - The string to reverse.

**Returns:**  
*  `string` - A new string in the reverse order of *utf8Str*.