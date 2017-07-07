`st.simulate_continuous.\__init\__(n=None,n0=None,nu=None)`

To initialise a continuous simulation object.
### Parameters
- **n**, the order of the simulation, _optional_.
- **n0**, the number of outputs, _optional_.
- **nu**, the number of inputs, _optional_.
### Notes
Initialisation with all values `None` requires values to be set using setABC. Given n, A is set to a random negative semi-definite n x n matrix, C is set to the n x n identity, B remains `None. Given n and n0, C is set to a random n x n0 matrix. Given n, n0 and nu, B is set to a random n x nu matrix.
`plot_points` is set to 100 by default. `x0` is set to a random n vector.
### Example Usage

    example = st.simulate_cont(4,5,6)