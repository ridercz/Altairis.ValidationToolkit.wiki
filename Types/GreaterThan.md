# GreaterThan 

Validates if given value is greater than value of some other property.

## Attribute 

    [GreaterThan("Minimum")]                    // value of this property must be greater than value of property Minimum.
    [GreaterThan("Minimum", AllowEqual = true)] // value of this property must be greater or equal to value of property Minimum.