# SIMULATION-OF-MEAN-AND-VARIANCE-USING-SCILAB

# AIM: 
To write a program for mean, variance and cross correlation in SCILAB and verify the output. 
# EQUIPMENTS NEEDED:
Computer with i3 Processor 

SCI LAB
# Algorithm:
1.Define	the	Function:	Specify the	function	you	want	to	simulate.	For	example, f(x)=sin⁡(x)f(x) = \sin(x)f(x)=sin(x) or any other function. 

2.Generate Sample Points: Decide on the range and the number of sample points. Generate these sample points within the desired range. 

3.Evaluate the Function: Compute the function values at each of these sample points. 

4.Compute Mean, Variance and Cross Correlation: Use Scilab's functions to calculate the mean and variance of the computed function values. 

5.Display Results: Output the computed mean variance and Cross Correlation

# PROCEDURE 
Refer Algorithms and write code for the experiment. 

Open SCILAB in System 

Type your code in New Editor 

Save the file 

Execute the code 

If any Error, correct it in code and execute again 

Verify the generated results
# PROGRAM
# MEAN
```
clear; clc; clear; 
//Mean Value
functionX=f(x), 
z=3*(1-x)^2,//Marginal Probability Density Function
X=x*z 
endfunction
a=0; 
b=1; 
EX=intg(a,b,f);//Mean value of X
function Y=c(y) 
z=3*(1-y)^2,//Marginal Probability Density Function
Y=y*z
endfunction
EY=intg(a,b,c);//Mean value of Y
disp(EX,"i)Mean of X =")
disp(EY," Mean of Y =")
```
# variance 
```
function X=g(x), 
z=3*(1-x)^2,//Marginal Probability Density Function 
X=x^2*z 
endfunction 
a=0; 
b=1; 
EX2=intg(a,b,g);
function Y=h(y) 
z=3*(1-y)^2,//Marginal Probability Density Function 
Y=y^2*z 
endfunction 
EY2=intg(a,b,h); 
vX2=EX2-(EX)^2;//Variance of X 
vY2=EY2-(EY)^2;//Variance of Y 
disp(vX2,"ii)Variance of X"); 
disp(vY2," Variance of Y");
```
# cross correlation
```
x= input("type in the reference sequence="); 
y= input("type in the second sequence="); 
n1=max(size(y))-1; 
n2=max(size(x))-1; 
r=corr(x,y,n1);
plot2d3('gnn',r);
```
# OUTPUT:
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/39fd8851-079b-4653-9701-af2c0f363e6d" />
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/005436ba-fcda-40a0-bd78-915880d6bb67" />
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/cef3576e-293a-42c8-b83d-0e7dace95535" />
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/e7bf4876-6113-426d-9e70-0b9d72dc2295" />


# RESULT:
Thus the mean , variance and cross correlation are executed in Scilab and output is verified.

 
