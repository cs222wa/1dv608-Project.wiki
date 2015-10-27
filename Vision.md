# Project Vision

## Problem
When I make clothes - specifically skirts, there are specified mathemathic formulas that are used to calculate the radius of the waist and length of the skirt etc. 
These are formulas that I tend to forget in between the times I make a new skirt and I also must re-calculate all the measurements to make sure that I've got the formula down right.

## Solution
Create an application which have these formulas ready to use and can adapt the formula depending on what type of skirt I want to make - this way I'll know for sure that the calculations are correct, every time I calculate the measurements for a new skirt.

## Basic Functionality

The application shall be able to recieve a measurement of the waistline (circumference) in cm, along with a choice of at least 2 skirt models and with this information be able to calculate the measurements that shall be drawn up and cut in order to make the skirt.

The application shall also be able to calculate the minimum amount of fabric needed in order to make the skirt.

When the result of the calculations are displayed an image with the pattern shall be displayed along with the different measurements marked out with reference letters (A, B, C etc.) and corresponding letters shall be written out next to this image, along with the calculated measurements.
Instructions for how the fabric shall be folded before cutting it shall be displayed and correspond with the selected skirt type.

If no waist measurement or skirt length has been given, an error message shall be displayed where the user is told to enter a number over 30cm. 

After recieving the instructions for a skirt model and performed the desired calculations, the user shall be able to re-use the same measurements again without having to re-type them into the form in order to calculate another skirt model.

A list of the ten most recent, unique calculations shall be stored and displayed, containing the calculated skirts model type, waist measurement and length.


##Code specifications

The application will be written in PHP while using the MVC model and will focus on the following: 

* Avoiding string dependencies and use of arrays
* Implementing MVC correctly
* No libraries or javascript is used
* HTML follows web standards
* The entire application will be displayed on one page only (index.php)
* Error handling
* Persistant storage is used
* Make sure the application works in both Google Chrome, Mozilla Firefox and Internet Explorer.