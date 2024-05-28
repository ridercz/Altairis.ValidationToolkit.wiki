Validates if a given string is valid rodné číslo ("birth number" the personal identifier of a physical person used in Czech republic). The validation algorithm is derived from § 13 of the Czech law no. 133/2000.

## Attribute

```c#
[RodneCislo]
```

## Template result

```html
<input type="text" class="rodne-cislo" />
```

## Notes

There is also class `Altairis.ValidationToolkit.LogicalTypes.RodneCislo` which represents the logical data type.

Use the `Parse` and `TryParse` methods to parse strings as rodné číslo. All characters except decimal numbers are ignored. Instance has the following read-only properties:

* `BirthDate` - date of birth of the person.
* `SequenceNumber` - number discriminating persons born on the same day.
* `Gender` - male or female.
* `IsExtraSequence` - determines where second set of sequence numbers was used.

Instance has the following methods:

* `ToString()` - returns value with `/` separator;
* `ToString(useSeparator: false)` - returns value without the separator.