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
- _st.simulate_disc_
### [Setting matrices](https://github.com/vandanparmar/SURFcode/wiki/Setting-Continuous-Matrices)
- setABC
- setA
- setB
- setC
- setx0
- _st.random_mat_
- _st.random_nsd_

### [Getting Values](https://github.com/vandanparmar/SURFcode/wiki/Getting-Continuous-Values)
- get_x
- get_y
- get_C_dim
### [Plotting and Saving](https://github.com/vandanparmar/SURFcode/wiki/Plotting-and-Saving-Continuous-Simulations)
- set_plot_points
- plot
- plot_x
- plot_y
- save_state
- save_output
## Discrete Simulation

### [Initialise](https://github.com/vandanparmar/SURFcode/wiki/Initialise-Continuous)
- _st.simulate_cont_
### [Setting matrices](https://github.com/vandanparmar/SURFcode/wiki/Setting-Continuous-Matrices)
- setABC
- setA
- setB
- setC
- setx0
- _st.random_mat_
- _st.random_nsd_

### [Getting Values](https://github.com/vandanparmar/SURFcode/wiki/Getting-Continuous-Values)
- get_x
- get_y
- get_C_dim
### [Plotting and Saving](https://github.com/vandanparmar/SURFcode/wiki/Plotting-and-Saving-Continuous-Simulations)
- set_plot_points
- plot
- plot_x
- plot_y
- save_state
- save_output
