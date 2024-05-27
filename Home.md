# Home

**Altairis Validation Toolkit** is set of attributes and editor templates for dynamically validating and generating input models for ASP.NET Razor Pages and ASP.NET MVC Core.

## About the editor templates

The editor templates evolved from the base templates included in Razor, which are optimized for Bootstrap. My templates are not optimized for Bootstrap (I don't know and use it), but follow the same scheme. Of course, you are welcome and expected to modify the templates to suit your needs.

## Included attributes and editor templates

Name                                                     | Attribute | Template | Notes
-------------------------------------------------------- | :-------: | :------: | ------------------------------------
[`Boolean`](Types/Types/Boolean)                         | -         | yes      |
[`Byte`](Types/Types/Byte)                               | -         | yes      |
[`Collection`](Types/Types/Collection)                   | -         | yes      |
[`Color`](Types/Types/Color)                             | yes       | yes      |
[`Currency`](Types/Types/Currency)                       | -         | yes      | `[DataType(DataType.Currency)]`
[`CzechBankAccount`](Types/Types/CzechBankAccount)       | yes       | -        |
[`Date`](Types/Types/Date)                               | -         | yes      | `[DataType(DataType.Date)]`
[`DateTime`](Types/Types/DateTime)                       | -         | yes      |
[`Decimal`](Types/Types/Decimal)                         | -         | yes      |
[`EmailAddress`](Types/Types/EmailAddress)               | -         | yes      | `[DataType(DataType.EmailAddress)]`
[`GreaterThan`](Types/Types/GreaterThan)                 | yes       | -        |
[`HiddenInput`](Types/Types/HiddenInput)                 | -         | yes      |  `[HiddenInput]`
[`Html`](Types/Types/Html)                               | -         | yes      | `[DataType(DataType.Html)]`
[`Ico`](Types/Types/Ico)                                 | yes       | yes      |
[`IFormFile`](Types/Types/IFormFile)                     | -         | yes      |
[`IFormFileCollection`](Types/Types/IFormFileCollection) | -         | yes      |
[`Int16`](Types/Types/Int16)                             | -         | yes      |
[`Int32`](Types/Types/Int32)                             | -         | yes      |
[`Int64`](Types/Types/Int64)                             | -         | yes      |
[`Markdown`](Types/Types/Markdown)                       | yes       | yes      |
[`MultilineText`](Types/Types/MultilineText)             | -         | yes      | `[DataType(DataType.MultilineText)]`
[`Object`](Types/Types/Object)                           | -         | yes      |
[`Password`](Types/Types/Password)                       | -         | yes      | `[DataType(DataType.Password)]`
[`PhoneNumber`](Types/Types/PhoneNumber)                 | -         | yes      | `[DataType(DataType.PhoneNumber)]`
[`PostalCode`](Types/Types/PostalCode)                   | -         | yes      | `[DataType(DataType.PostalCode)]`
[`RequiredEmptyWhen`](Types/Types/RequiredEmptyWhen)     | yes       | -        |
[`RequiredWhen`](Types/Types/RequiredWhen)               | yes       | -        |
[`RodneCislo`](Types/Types/RodneCislo)                   | yes       | yes      |
[`Select`](Types/Types/Select)                           | yes       | yes      |
[`Single`](Types/Types/Single)                           | -         | yes      |
[`Slider`](Types/Types/Slider)                           | yes       | yes      |
[`String`](Types/Types/String)                           | yes       | yes      |
[`Text`](Types/Types/Text)                               | -         | yes      |
[`Time`](Types/Types/Time)                               | -         | yes      | `[DataType(DataType.Time)]`
[`UInt16`](Types/Types/UInt16)                           | -         | yes      |
[`UInt32`](Types/Types/UInt32)                           | -         | yes      |
[`UInt64`](Types/Types/UInt64)                           | -         | yes      |
[`Upload`](Types/Types/Upload)                           | -         | yes      |
[`Url`](Types/Types/Url)                                 | -         | yes      | `[DataType(DataType.Url)]`
[`YearOffset`](Types/Types/YearOffset)                   | yes       | -        |
     