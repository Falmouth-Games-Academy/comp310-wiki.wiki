# Binary Coded Decimal (BCD)

This is a process for converting decimal numbers into their binary equivalents [[1]](https://www.electronics-tutorials.ws/binary/binary-coded-decimal.html). This is useful for us as programmers as it means that we can program using the form factor we are more familiar with as humans. This helps to open up our possibilities as we can then make more complex systems where we may not know the numbers being used.
 
### How it works.

BCD works by taking each digit from the decimal number given and converting it to the binary equivalent [[2]](https://en.wikipedia.org/wiki/Binary-coded_decimal). All the binary numbers generated are then combined to form a binary number. For example: 

![BCD example](http://tiij.org/issues/issues/spring98/electronics/tapper/img00056.gif)

#### Breaking Down The Above Example

To clarify BCD is **not** the same as representing the same number in binary form. For the example above, 2709 in binary would be 101010010101 [[3]](https://www.rapidtables.com/convert/number/decimal-to-binary.html?x=2709), which would require 12 bits to store [[4]](https://nptel.ac.in/courses/122104019/numerical-analysis/Rathish-kumar/num1/new3.htm). First the number is split into individual digits (e.g. 2, 7, 0, 9) [[1]](https://www.electronics-tutorials.ws/binary/binary-coded-decimal.html).

Each digit is converted into the binary equivalent, 4 bits can store up to 1111 which, using the table below, is (2^3 + 2^2 + 2^1 + 2^0 = 8 + 4 + 2 + 1 = 15 (decimal). Which is enough to show all 9 single digits of decimal.

The table below [[1]](https://www.electronics-tutorials.ws/binary/binary-coded-decimal.html) shows the conversion of a decimal number into a 4 bit binary number. The binary representation has been added to show which bit each of the 4 bits represents.

<table>
    <tr>
        <th>Binary Power</th>
        <th>2^3</th>
        <th>2^2</th> 
        <th>2^1</th>
        <th>2^0</th>
    </tr>
    <tr>
        <th>Binary Weight</th>
        <th>8</th>
        <th>4</th>
        <th>2</th>
        <th>1</th>
    </tr>
    <tr>
        <th>Binary Representation</th>
        <th>1000</th>
        <th>0100</th>
        <th>0010</th>
        <th>0001</th>
    </tr>
</table>

Using the above table again, working backwards, we can convert each of the 4 decimal digits of 2709.
* 2 = 8x0 + 4x0 + 2x1 + 1x0 = 0010
* 7 = 8x0 + 4x1 + 2x1 + 1x1 = 0111
* 0 = 8x0 + 4x0 + 2x0 + 1x0 = 0000
* 9 = 8x1 + 4x0 + 2x0 + 1x1 = 1001

## References
* [1] [Binary Coded Decimal](https://www.electronics-tutorials.ws/binary/binary-coded-decimal.html)

* [2] https://en.wikipedia.org/wiki/Binary-coded_decimal

* [3] https://www.rapidtables.com/convert/number/decimal-to-binary.html?x=2709

* [4] https://nptel.ac.in/courses/122104019/numerical-analysis/Rathish-kumar/num1/new3.htm