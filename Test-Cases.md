# Test Cases

##Negative Testing

### Test Case 1.1 – No waist measurement

Instructions | Expected Results | 
------------ | ---------------- | 
|The Calculate button is clicked without a waist measurement input | An error message is shown that a waist measurement must be entered. No pattern, instructions or calculation is displayed |	

## Test Case 1.2 – No skirt length
Instructions | Expected Results | 
------------ | ---------------- | 
The Calculate button is clicked without a skirt length input | An error message is shown that a skirt length must be entered. No pattern, instructions or calculation is displayed | 				

## Test Case 1.3 – No input
Instructions | Expected Results | 
------------ | ---------------- | 
The Calculate button is clicked without any input | An error message is shown that a waist measurement and a skirt length must be entered. No pattern, instructions or calculation is displayed | 	

## Test Case 1.4 – Waist measurement not valid
Instructions | Expected Results | 
------------ | ---------------- | 
Waist measurement input is written with letters or invalid characters and the Calculate button is clicked. | An error message is shown that the entered value for waist measurement is not a valid number. No pattern, instructions or calculation is displayed | 

## Test Case 1.5 – Skirt length not valid
Instructions | Expected Results |  
------------ | ---------------- |
Skirt length input is written with letters or invalid characters and the Calculate button is clicked.| An error message is shown that the entered value for skirt length is not a valid number. No pattern, instructions or calculation is displayed |  

## Test Case 1.6 – Waist measurement too low
Instructions | Expected Results | 
------------ | ---------------- | 
Waist measurement input is 10 or lower. Calculate button is clicked. | An error message is shown that the entered value for waist measurement is too low. No pattern, instructions or calculation is displayed | 

## Test Case 1.7 – Skirt length too low
Instructions | Expected Results |  
------------ | ---------------- | 
Skirt length input is 10 or lower. Calculate button is clicked. | An error message is shown that the entered value for Skirt length is too low. No pattern, instructions or calculation is displayed | 	
			
##Positive Testing

## Test Case 2.1 – Full Circle Skirt Calculation
Instructions | Expected Results | 
------------ | ---------------- |
Form is filled out with valid information and skirt model Full Circle is selected. Calculations button is clicked. | A pattern with correct folding instructions and calculated radius, length and minimum fabric measurements is displayed. The previously intered information is saved in the calculation form along with the skirt type selection. The skirt is stored in the list of previous calculations. |	
			

## Test Case 2.2 –  Half Circle Skirt Calculation
Instructions | Expected Results |  
------------ | ---------------- |
Form is filled out with valid information and skirt model Half Circle is selected. Calculations button is clicked.| A pattern with correct folding instructions and calculated radius, length and minimum fabric measurements is displayed. The previously intered information is saved in the calculation form along with the skirt type selection. The skirt is stored in the list of previous calculations. |	
			

## Test Case 2.3 – Repeated Full Circle Skirt Calculation 
Instructions | Expected Results |
------------ | ---------------- | 
Skirt model Full Circle is selected and the form is filled out with valid information that's already been stored and is visible in the previous calculations list. Calculations button is clicked. | The pattern with correct folding instructions and calculated radius, length and minimum fabric measurements is displayed. The previously intered information is saved in the calculation form along with the skirt type selection. The skirt is NOT stored in the list of previous calculations. | 	
			

## Test Case 2.4 – Repeated Half Circle Skirt Calculation
Instructions | Expected Results | 
------------ | ---------------- | 
Skirt model Half Circle is selected and the form is filled out with valid information that's already been stored and is visible in the previous calculations list. Calculations button is clicked. | The pattern with correct folding instructions and calculated radius, length and minimum fabric measurements is displayed. The previously intered information is saved in the calculation form along with the skirt type selection. The skirt is NOT stored in the list of previous calculations. | 	
			