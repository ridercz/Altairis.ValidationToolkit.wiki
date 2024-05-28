Validates if given string is valid Czech bank account number. Expects value to be in form `prefix-number/bankcode`, where the `prefix-` part is optional.

## Attribute

```c#
[CzechBankAccount]
```

## Notes

By default, the validator uses hardcoded list of valid bank codes, taken from the Czech National Bank website. The values are fairly static, usually only the company names (which are not used) are changed, not the numbers themselves. But the validation mechanism is extensible.

You can use the `OnlineBankCodeValidator`, which downloads the list of valid codes from CNB website. To do that, register the class to IoC/DI container:

```c#
builder.Services.AddSingleton<IBankCodeValidator>(new OnlineBankCodeValidator());
```

You can also turn off the bank code validation globally by using the `EmptyBankCodeValidator`, which will validate any four digit number:

```c#
builder.Services.AddSingleton<IBankCodeValidator>(new EmptyBankCodeValidator());
```

Additionally, you can create your own validator by implementing the `IBankCodeValidator` interface.