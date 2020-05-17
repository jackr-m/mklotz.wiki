# My Inch to Milimeter Conversion Programs

There are 3 programs I have created to handle inch to milimeter (and vice versa) conversions:
- \SUBS\INCHTOMM
- \SUBS\MMTOINCH
- \SUBS\INMMCONV

## INCHTOMM
----
This program is pretty self explanatory.

You are prompted to input your measurement in inches:
```
Inch measurement [0.1969] in ? 
```
The default value is approximately 5 milimeters.

The output looks like:
```
0.1969 in = 5.001 mm
```
Note that the inch measurement is always exactly what was entered while the milimeter conversion is always rounded to 3 decimal places, as that is generally the limit of what is measureable in the shop (or a little beyond).  If doing high precision work with a CMM or something, just use the correct units in the first place!  Kidding, just change the rounding in the code.

The program will immediately prompt for another measurement for rapid conversions.  If "q" is entered, the program will be exited.

## MMTOINCH
----
This program is also pretty self explanatory.

You are prompted to input your measurement in inches:
```
Milimeter measurement [5] mm ?
 ```
The default value is approximately 0.1969.

The output looks like:
```
5.0 mm = 0.1969 in
```
Note that the inch measurement is always exactly what was entered while the milimeter conversion is always rounded to 4 decimal places, as that is generally the limit of what is measureable in the shop (or a little beyond).  If doing high precision work with a CMM or something, change the rounding in the code.

The program will immediately prompt for another measurement for rapid conversions.  If "q" is entered, the program will be exited.

## INMMCONV
----
This is the evolved version of the previous two programs.

Here, the user is prompted to pick which conversion they want to do (this can be changed later):
```
(M)ilimeter Conversion or [I]nch Conversion ? 
```
The default input is to convert from inches to milimeters because I generally only have inch calipers.

The program then goes into the same routine that INCHTOMM or MMTOINCH run.

The exception is that while 'q' can be entered to exit, 'c' can also be entered to change between conversions.

For instance, if you are converting from inches to milimeters and press 'c', you will switch to milimeter to inch conversion.