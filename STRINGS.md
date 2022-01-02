String is array of chars, writes in double quotes.

`char *string = "STRING"`
pointer string points to the address of first char.

![](https://drive.google.com/uc?id=11PCQRlAccIFBn_TjIh3QaFfSikmxVHXk)

`"STRING\0"` Zero in the end (binary 00000000) shows the end of the string.


COMPARE STRINGS
to compare the string you have to use strcompare, because you cant compare the pointers to beginning of the string


`
#include <cs50.h>

 #include <stdio.h>

 #include <string.h>

 int main(void)

 {
    char *s = get_string("s: ");

    char *t = get_string("t: ");

    if (strcmp(s, t) == 0)
    {
        printf("Same\n");
    }
    else
    {
        printf("Different\n");
    }
 }

`

