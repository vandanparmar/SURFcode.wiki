### `simulate_disc.setABC(A,C=None,B=None)`

to set the 3 matrices of a `simulate_disc` object.
### Parameters

- **A**, principal n x n matrix of simulation.
- **C**, output n x n0 matrix of simulation, _optional_.
- **B**, input n x nu matrix of simulation, _optional_.

### Notes

Setting `A` with no given `C` sets `C` to n x n identity.

### Example Usage

    example = st.simulate_disc()
    A = np.array([[1,0],[0.1,1]])
    C = np.array([[4,5]])
    example.setABC(A,C)

### `simulate_disc.setA(A)`

to set the principal n x n matrix of a discrete simulation.

### Parameters

- **A**, the principal n x n matrix of a discrete simulation.

### `simulate_disc.setB(B)`

to set the input n x nu matrix of a discrete simulation.

### Parameters

- **B**, the input n x nu matrix of a discrete simulation.

### `simulate_disc.setC(C)`

to set the output n x n0 matrix of a discrete simulation.

### Parameters

- **C**, the output n x n0 matrix of a discrete simulation.

### `simulate_discsetx0(x0)`

to set the initial value of a discrete simulation.

### Parameters

- **x0**, the initial n dimensional vector of a discrete simulation.

### `st.random_mat(a,b)`

to generate a random a x b matrix.

### Parameters

- **a**, first dimension of generated matrix.
- **b**, second dimension of generated matrix.

### `st.random_unit(n)`

to generate a random n x n matrix with eigenvalues of modulus less than or equal to one.

### Parameters

- **n**, the dimensions of generate n x n matrix.