# Attribute Manager

Allows the addition/editing of attributes, including renaming and changing Attribute Types. This will eventually replace the [Local to Global Option Set Converter](https://xrmoptionsetconverter.codeplex.com/)

## Example Videos

* [Convert a text field to a global option set](https://youtu.be/OegYC4Hwm4I) - Shows how to convert a text field to a global option set, as well as a walk through of installing the Attribute Manager, and how some of the settings work.
* [Convert a local option set to a global](https://youtu.be/NgyvtpBrY0Q) - Shows how to convert a Local Option Set to a Global Option Set.  Also shows how to handle any errors that occur while the tool is running.

## Mapping Values

Automatic the Attribute Manager will attempting to cast the current value type to the new value.  So if the current type was an int, and you've changed it to a money, or option set, or decimal, no problems!  It should just work!  If your current value is a text value for Countries lets say, and you're trying to convert it to an option set, it doesn't know how to cast it from a string to an option set since "Canada" is not a number.  Here is where the mapping file can help!  It is pretty simple, it should be a comma delimited file with the current value, comma, then the new value.

So in the example case of Countries:

```
Canada, 1
United States, 2
USA, 2
US, 2
```

Each time a value is found in the text field, it will search for the value in the mapping file, and use that value in stead.