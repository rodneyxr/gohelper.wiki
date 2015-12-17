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