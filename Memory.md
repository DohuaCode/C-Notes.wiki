`& `- gets an address of variable in memory 

`a = 5 ` :`a` variable is equals to  value  `5`, if you go to address `a` you will get `5` value

`&a` = address of  variable `a` , it will be like `0x587756` HEX,  this address stores value `5`

`*`shows value,   stored in address

`a=5` declare varialbe with value 5

`int* p`  declare pointer

`p = &a`   pointer `p`  points on  address of a variable, `p`  is equal to address of `a` variable, for example `0x123`

`*p = 5`  unpacks the value stored in address `p` and equals to `5`


`POINTER ` is a variable which stores a HEX address of  another variable, **has a memory address datatype**. Pointer points on the first element of data series like array of chars or integers.

Pointer has an datatype designator **like int, char, float**
If pointer has a INT designator it points on first 8 bytes of data, if char then first byte.

Pointer can be moved by incerement and decrement by  some int number  like` p + 1` or `p - 3`
Pointer itself has 8 BYTE SIZE

`#include <stdio.h>`

`int main(void)`

`{`

   `int n = 50;`

   `int *p = &n;`

   `printf("%p\n", p);`

`}`