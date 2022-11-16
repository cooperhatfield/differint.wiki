There are many functions in the differint package to calculate fractional differintegrals. Click on one for more details...

Function | Usage
------------- | -----
[GLpoint](#GLpoint) | Computes the GL differintegral at a point
[GL](GL) | Computes the GL differintegral over an entire array of function values using the Fast Fourier Transform
[GLI](GLI) | Computes the improved GL differintegral over an entire array of function values
[RLpoint](RLpoint) | Computes the RL differintegral at a point
[RL](RL) | Computes the RL differintegral over an entire array of function values using matrix methods
[CaputoL1point](CaputoL1point) | Computes the Caputo differintegral at a point using the L1 algorithm
[CaputoL2Cpoint](CaputoL2Cpoint) | Computes the Caputo differintegral at a point using the L2C algorithm
[PCsolver](PCsolver) | Solves IVPs for fractional ODEs of the form ${}^CD^\alpha[y(x)]=f(x,y(x))$ using the predictor-corrector method

### GLpoint
**`differint.GLpoint(alpha, f_name, domain_start=0., domain_end=1., num_points=100)`**

<ul>

Computes the GL fractional derivative of a function at a point, given by `domain_end`.


`alpha` : float <br/>
The order of the differintegral to be computed.<br/>

`f_name` : function handle, lambda function, list, or 1d-array of function values<br/>
This is the function to be differintegrated.<br/>

`domain_start` : float<br/>
The left-endpoint of the function domain. Default value is 0.<br/>

`domain_end` : float<br/>
The right-endpoint of the function domain; the point at which the differintegral is being evaluated. Default 