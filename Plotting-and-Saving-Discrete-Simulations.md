### `simulate_disc.plot(ks, filename = None)`

to plot both _state_ and _output_ sharing x-axis, between given indices. Can save the resulting _states_ and _outputs_ to files.

### Parameters
- **ks**, the start and end index of the plot given in the form `[start,end]`.
- **filename**, filename to save _state_ and _output_ to, does not save if no filename specified, __optional__.

### `simulate_disc.plot_x(ks, filename = None)`

to plot the _state_ between given indices. Can save the results to a file.

### Parameters
- **ks** the start and end index of the plot given in the form `[start,end]`
- **filename**, filename to save _states_ to, does not save if no filename specified, __optional__.

### `simulate_disc.plot_y(ks, filename = None)`

to plot the _output_ points between given indices. Can save the results to a file.

### Parameters
- **ks** the start and end index of the plot given in the form `[start,end]`
- **filename**, filename to save _outputs_ to, does not save if no filename specified, __optional__.

### `simulate_disc.save_state(filename, ks, xs = None)`

to save a specified number of _state_ values of a simulation between given ks to a file.

### Parameters
- **filename**, filename to save _state_ to.
- **times**, the start and end indices to save given in the form `[start,end]`.
- **xs**, prespecified x values to save, __optional__.

### `simulate_cont.save_output(filename, ks, ys = None)`

to save a specified number of _output_ values of a simulation between given ks to a file.

### Parameters
- **filename**, filename to save _output_ to.
- **ks**, the start and end indices to save given in the form `[start,end]`.
- **ys**, prespecified y values to save, __optional__.
