

    Console.WriteLine("{0,-20} {1,5}\n", "Name", "Hours");

or with C# 6.0 string interpolation:

    var name = "Name";
    var hours = "Hours";

    Console.WriteLine($"{name ,-20} {hours ,5}\n");

[MSDN](https://msdn.microsoft.com/en-us/library/txafckwd.aspx)

>The optional alignment component is a signed integer indicating the preferred formatted field width. If the value of alignment is less than the length of the formatted string, alignment is ignored and the length of the formatted string is used as the field width. The formatted data in the field is right-aligned if alignment is positive and left-aligned if alignment is negative. If padding is necessary, white space is used. The comma is required if alignment is specified.