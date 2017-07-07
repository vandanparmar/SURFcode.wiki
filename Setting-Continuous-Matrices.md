### `simulate_cont.setABC(A,C=None,B=None)`

to set the 3 matrices of a `simulate_cont` object.
### Parameters

- **A**, principal n x n matrix of simulation.
- **C**, output n x n0 matrix of simulation, _optional_.
- **B**, input n x nu matrix of simulation, _optional_.

### Notes

Setting `A` with no given `C` sets `C` to n x n identity.

### Example Usage

    example = st.simulate_cont()
    A = np.array([[1,0],[0.1,1]])
    C = np.array([[4,5]])
    example.setABC(A,C)

### `simulate_cont.setA(A)`

to set the principal n x n matrix of a continuous simulation.

### Parameters

- **A**, the principal n x n matrix of a continuous simulation.

### `simulate_cont.setB(B)`

to set the input n x nu matrix of a continuous simulation.

### Parameters

- **B**, the input n x nu matrix of a continuous simulation.

### `simulate_cont.setC(C)`

to set the output n x n0 matrix of a continuous simulation.

### Parameters

- **C**, the output n x n0 matrix of a continuous simulation.

### `simulate_cont.setx0(x0)`

to set the initial value of a continuous simulation.

### Parameters

- **x0**, the initial n dimensional vector of a continuous simulation.

### `st.random_mat(a,b)`

to generate a random a x b matrix.

### Parameters

- **a**, first dimension of generated matrix.
- **b**, second dimension of generated matrix.

### `st.random_nsd(n)`

to generate a random n x n negative semi-definite matrix.

### Parameters

- **n**, the dimensions of generate n x n matrix.


