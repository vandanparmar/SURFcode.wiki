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

### [Initialise](https://github.com/vandanparmar/SURFcode/wiki/Initialise-Continuous)
- _st.simulate_cont_
### [Setting matrices](https://github.com/vandanparmar/SURFcode/wiki/Setting-Continuous-Matrices)
- setABC(A,C,B)
- setA(A)
- setB(B)
- setC(C)
- setx0(x0)
- _st.random_mat(a,b)_
- _st.random_nsd(n)_

### [Getting Values](https://github.com/vandanparmar/SURFcode/wiki/Getting-Continuous-Values)
- get_x(time)
- get_y(time)
- get_C_dim()
### [Plotting and Saving](https://github.com/vandanparmar/SURFcode/wiki/Plotting-and-Saving-Continuous-Simulations)
- set_plot_points(points)
- plot([start_time,end_time])
- plot_x([start_time,end_time])
- plot_y([start_time,end_time])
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

 