### `simulate_cont.set_plot_points(points)`

to set the number of plotted points and the default number of saved points.

### Parameters
- **points**, the number of points to plot or save.

### Notes
Set by default to 100.

### `simulate_cont.plot(times, plot_points = None, filename = None)`

to plot both _state_ and _output_ sharing x-axis, using a given number of points. Can save the resulting _states_ and _outputs_ to files.

### Parameters
- **times**, the start and end times of the plot given in the form `[start,end]`.
- **plot_points**, the number of plot points to use, will use `self.plot_points` if not specified, __optional__.
- **filename**, filename to save _state_ and _output_ to, does not save if no filename specified, __optional__.

### `simulate_cont.plot_x(times, plot_points = None, filename = None)`

to plot the _state_ using a given number of points. Can save the results to a file.

### Parameters
- **times**, the start and end times of the plot given in the form `[start,end]`.
- **plot_points**, the number of plot points to use, will use `self.plot_points` if not specified, __optional__.
- **filename**, filename to save _states_ to, does not save if no filename specified, __optional__.

### `simulate_cont.plot_y(times, plot_points = None, filename = None)`

to plot the _output_ using a given number of points. Can save the results to a file.

### Parameters
- **times**, the start and end times of the plot given in the form `[start,end]`.
- **plot_points**, the number of plot points to use, will use `self.plot_points` if not specified, __optional__.
- **filename**, filename to save _outputs_ to, does not save if no filename specified, __optional__.

### `simulate_cont.save_state(filename, times, plot_points = None, xs = None)`

to save a specified number of _state_ values of a simulation between given times to a file.

### Parameters
- **filename**, filename to save _state_ to.
- **times**, the start and end times of the plot given in the form `[start,end]`.
- **plot_points**, the number of plot points to save, will use `self.plot_points` if not specified, __optional__.
- **xs**, prespecified x values to save, __optional__.

### `simulate_cont.save_output(filename, times, plot_points = None, xs = None)`

to save a specified number of _output_ values of a simulation between given times to a file.

### Parameters
- **filename**, filename to save _output_ to.
- **times**, the start and end times of the plot given in the form `[start,end]`.
- **plot_points**, the number of plot points to save, will use `self.plot_points` if not specified, __optional__.
- **xs**, prespecified x values to save, __optional__.
