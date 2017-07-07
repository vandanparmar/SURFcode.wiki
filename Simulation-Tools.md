Tools for carrying out [continuous](#continuous-simulation) and [discrete](#discrete-simulation) simulations.

To utilise, in a new python file, start with,
    
    import sim_tools as st

Current dependencies:
- numpy
- scipy
- matplotlib
- graph_tools
- networkx
- json

## Continuous Simulation

### Initialise
### Setting matrices
    example.setABC(A,C,B)
    example.setA(A)
    example.setB(B)
    example.setC(C)
    st.random_mat(a,b)
    st.random_nsd(n)
### Setting initial conditions
    example.setx0([x0_1,x0_2,...,x0_n])

### Getting values
    example.get_x(time)
    example.get_y(time)
### Plotting
    example.set_plot_points(points)
    example.plot([start_time,end_time])
    example.plot_x([start_time,end_time])
    example.plot_y([start_time,end_time])
## Discrete Simulation

### Initialise
    example = st.simulate_disc(n,n0,nu)
### Setting matrices
    example.setABC(A,C,B)
    example.setA(A)
    example.setB(B)
    example.setC(C)
    st.random_mat(a,b)
    st.random_unit(n)
### Setting initial conditions
    example.setx0([x0_1,x0_2,...,x0_n])

### Getting values    
    example.get_x(k)
    example.get_y(k)
### Plotting
    example.plot([start_k,end_k])
    example.plot_x([start_k,end_k])
    example.plot_y([start_k,end_k])

 