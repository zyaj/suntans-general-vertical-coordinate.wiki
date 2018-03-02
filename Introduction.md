The [SUNTANS](https://github.com/ofringer/suntans) model aims for nonhydrostatic ocean modeling with unstructured grid. Its details have been described by Prof. Fringer ([paper link](https://www.sciencedirect.com/science/article/pii/S1463500306000394)). 

With the latest development, the basic information of this beta version can be summarized as
1. **Equation**: The model solves the nonhydrostatic Reynolds-averaged Navier Stokes Equation.
2. **Time-steping schemes**: theta method, AI2 and AM2 for implicit scheme, AB2, AX2 and AB3 for explicit schemes.
3. **Spacial schemes**: 2nd-order central-difference scheme for the calculation of gradients, and the TVD scheme for the momentum advection.
4.