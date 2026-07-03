**Altairis Validation Toolkit** is set of attributes and editor templates for dynamically validating and generating input models for ASP.NET Razor Pages and ASP.NET MVC Core.

## About the editor templates

The editor templates evolved from the base templates included in Razor, which are optimized for Bootstrap. My templates are not optimized for Bootstrap (I don't know and use it), but follow the same scheme. Of course, you are welcome and expected to modify the templates to suit your needs.

## Included attributes and editor templates

Name                                         | Attribute | Template | Notes
-------------------------------------------- | :-------: | :------: | ------------------------------------
[`Boolean`](Boolean)                         | -         | yes      |
[`Byte`](Byte)                               | -         | yes      |
[`Collection`](Collection)                   | -         | yes      |
[`Color`](Color)                             | yes       | yes      |
[`Currency`](Currency)                       | -         | yes      | `[DataType(DataType.Currency)]`
[`CzechBankAccount`](CzechBankAccount)       | yes       | -        |
[`Date`](Date)                               | -         | yes      | `[DataType(DataType.Date)]`
[`DateOffset`](DateOffset)                   | yes       | -        |
[`DateTime`](DateTime)                       | -         | yes      |
[`Decimal`](Decimal)                         | -         | yes      |
[`EmailAddress`](EmailAddress)               | -         | yes      | `[DataType(DataType.EmailAddress)]`
[`GreaterThan`](GreaterThan)                 | yes       | -        |
[`HiddenInput`](HiddenInput)                 | -         | yes      |  `[HiddenInput]`
[`Html`](Html)                               | -         | yes      | `[DataType(DataType.Html)]`
[`Ico`](Ico)                                 | yes       | yes      |
[`IFormFile`](IFormFile)                     | -         | yes      |
[`IFormFileCollection`](IFormFileCollection) | -         | yes      |
[`Int16`](Int16)                             | -         | yes      |
[`Int32`](Int32)                             | -         | yes      |
[`Int64`](Int64)                             | -         | yes      |
[`Markdown`](Markdown)                       | yes       | yes      |
[`MultilineText`](MultilineText)             | -         | yes      | `[DataType(DataType.MultilineText)]`
[`Object`](Object)                           | -         | yes      |
[`Password`](Password)                       | -         | yes      | `[DataType(DataType.Password)]`
[`PhoneNumber`](PhoneNumber)                 | -         | yes      | `[DataType(DataType.PhoneNumber)]`
[`PostalCode`](PostalCode)                   | -         | yes      | `[DataType(DataType.PostalCode)]`
[`RequiredEmptyWhen`](RequiredEmptyWhen)     | yes       | -        |
[`RequiredWhen`](RequiredWhen)               | yes       | -        |
[`RodneCislo`](RodneCislo)                   | yes       | yes      |
[`Select`](Select)                           | yes       | yes      |
[`Single`](Single)                           | -         | yes      |
[`Slider`](Slider)                           | yes       | yes      |
[`String`](String)                           | -         | yes      |
[`Text`](Text)                               | -         | yes      |
[`Time`](Time)                               | -         | yes      | `[DataType(DataType.Time)]`
[`UInt16`](UInt16)                           | -         | yes      |
[`UInt32`](UInt32)                           | -         | yes      |
[`UInt64`](UInt64)                           | -         | yes      |
[`Upload`](Upload)                           | -         | yes      |
[`Url`](Url)                                 | -         | yes      | `[DataType(DataType.Url)]`
[`YearOffset`](YearOffset)                   | yes       | -        |

## Configuration validator

Since version 4.2.0 the library contains `RecursiveConfigurationOptionsValidator` class, which is intended for recursive validation of .NET app configuration.

To use it, put the following code to `Program.cs`:

```csharp
builder.Services.AddOptionsWithValidateOnStart<AppSettings>().Bind(builder.Configuration);
builder.Services.AddSingleton<IValidateOptions<AppSettings>>(sp => new RecursiveConfigurationOptionsValidator<AppSettings>());
```
