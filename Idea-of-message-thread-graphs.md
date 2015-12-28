The idea is to generate one graph for each message thread. This way, you don't need to perform the weakly connected component analysis at all. Graphviz works really well for graphs of small sizes (<50 nodes).

Each messaging thread is a directed tree with directed edge going from child mail to parent mail. If a mail elicits two responses these two child nodes should be shown at the same level. See the last example of the page http://graphs.grevian.org/example. The given example shows left to right layout; for us, top-to-bottom layout is preferable. You can see the full Graphviz documentation at http://www.graphviz.org/pdf/dotguide.pdf

The pygraphviz layout advice is also available at: http://stackoverflow.com/questions/22207802/pygraphviz-networkx-set-node-level-or-layer?rq=1

Since you are facing issues with pydot package, you can use pygraphviz package. Also don't try Gephi or any other manual tools at this stage.

Performing the following tasks in the given order may be useful.
1) generate each graph separately and store each graph in a separate file in GEXF format. (https://networkx.github.io/documentation/latest/reference/readwrite.gexf.html)

2) Write a python script to read each graph file, generate a png of graph by using pygraphviz package.
3) generate a matrix of images in step-2 into a collage png as described in previous mail. 