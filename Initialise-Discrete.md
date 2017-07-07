### `st.simulate_disc.__init__(n=None,n0=None,nu=None)`

To initialise a discrete simulation object.
### Parameters
- **n**, the order of the simulation, _optional_.
- **n0**, the number of outputs, _optional_.
- **nu**, the number of inputs, _optional_.
### Notes
Initialisation with all values `None` requires values to be set using setABC. Given n, A is set to a random n x n matrix with eigenvalues of modulus less than or equal to 1, C is set to the n x n identity, B remains `None`. Given n and n0, C is set to a random n x n0 matrix. Given n, n0 and nu, B is set to a random n x nu matrix.
`x0` is set to a random n vector.
### Example Usage

    example = st.simulate_disc(4,5,6)