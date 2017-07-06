Tools for generating and displaying networks and a network generation GUI.

To use the python tools,

    import graph_tools as gt

Current dependencies:

- numpy
- matplotlib
- networkx
- json

## Matrix Generation

# GUI
To use the GUI, open force_layout in a browser (preferrably chrome). Click to add a node, click and drag from one node to another to create links. Click download when done. The downloaded .json file can be imported into python using,

    example1 = gt.load_from_file('filename.json')
# Loading
Saved files can also be loaded using,

    example1 = gt.load_from_file('filename.txt')

# Saving
Adjacency matrices can be saved using,

    gt.save_to_file(example1,'example_save.txt')
# Random
    example2 = gt.generate_rand(n,p)

Function to generate random matrices, n is the number of nodes and p is the probability of an interlinking node being added. The resulting network is always connected.

# Related matrices generation
    laplacian1 = gt.generate_laplacian(example1)
    degree1 = gt.generate_degree(example1)
    incidence1 = gt.generate_incidence(example1)

The Laplacian, degree and incidence matrices of a given network can be computed using the above formulae.

# Plotting
A graph can be displayed using the following formula,

    show_graph(example1)
