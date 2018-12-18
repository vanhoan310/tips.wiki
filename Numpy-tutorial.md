> np.linspace(a,b,n) <br>

Compute max and argmax: 

> a.max(), a.argmax() <br>

Indices 

> x = np.arange(20).reshape(5, 4) <br>
> row, col = np.indices((2, 3)) <br>
> x[row, col] <br>
array([[0, 1, 2],
       [4, 5, 6]])
