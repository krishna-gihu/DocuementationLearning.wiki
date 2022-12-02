
/** @file main.c
 *  @brief An initial main.c
 *
 *  This file contains the array addition for
 *  main() function.
 *  
 *  Mainly for adding and array and producing an result
 *
 *  This is where you will eventually setup
 *  your array code and have it run.
 *
 *  @author Krishna A
 *  @bug No known bugs.
 */
//main program
```C
#include <stdio.h>    
int main()    
{    
    //Initialize array     
    int arr[] = {1, 2, 3, 4, 5};     
    int sum = 0;    
        
    //Calculate length of array arr    
    int length = sizeof(arr)/sizeof(arr[0]);    
        
    //Loop through the array to calculate sum of elements    
    for (int i = 0; i < length; i++) {     
       sum = sum + arr[i];    
    }      
    printf("Sum of all the elements of an array: %d", sum);    
    return 0;    
}```
