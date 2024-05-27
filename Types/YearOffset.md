# YearOffset 

Validates if given year (expressed as `int`) falls within defined offset from current year. Useful for validating birthdates etc.

## Attribute

    [YearOffset(-120, 0)] // year must be between from 120 years ago and current year.
    [YearOffset(0, 10)]   // year must be in next 10 years from now.