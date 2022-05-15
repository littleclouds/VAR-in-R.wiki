Welcome to the VAR-in-R wiki!

Vector Auto Regression- normally we find equation in time series where variables are either endogenous, exogenous or mixed of both.  But some time we are in situation that dependent variable is explained by lagged value of itself and other variables and its lagged variable. in such cases we are authorized to use VAR.
The term auto regression in the VAR is there because we are have lag of dependent variable in the right hand side of the equation.

This can be illustrated via example as done in the code later
we have two variable. 
PDI- personal disposable income
PCE- personal consumption expenditure

Theoretically we know that consumption will always depend upon income. But in some case we can think that income is dependent upon consumption as well. This relation is not limited.

**PDI**= _a_+ sigma(j=1,k)_Bj_. **PCE**t-j + sigma(j=1,k)__Cj__. **PDI**t-j +_U1t_
**PCE**= _a_+ sigma(j=1,k)_Bj_. **PCE**t-j + sigma(j=1,k)__Cj__. **PDI**t-j +_U1t_

with these equation we are showing that our variables are not only inter related, their lagged values also related.
through VAR and Granger test we can find the relation, establish the model equation and forecast the future outcome based on VAR model  