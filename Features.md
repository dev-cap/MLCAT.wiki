**This page contains the features of MLCAT listed out:**

- MLCAT uses different analysis procedures for examining the author interactions from different mailing list threads or mails of the same thread.
- Data Preprocessing involves extraction of header information two predefined classes available in the Python Standard Library: Mailbox and Message, for accessing and manipulating on-disk mailboxes and the messages they contain respectively in case of .MBOX files. For the email stream of the mailing list, the mail headers are extracted and the From, To, CC, Message-ID, In-Reply-To and the time-stamp fields are saved.
to a JSON file. 
- Graphs are generated to demonstrate the interaction between authors and all users for each message thread. Width height tables are used as a representation of the number of nodes in the graph. 
The analysis of the threads in the mailing list utilizes the graph_nodes.csv, graph_edges.csv and clean_data.json files generated during the data collection process.
- The analysis is centered on the following lines, thread width-height table, thread length analysis and message arrival time analysis.
- Suggested server model involves modeling each user as a server in a circle where each server can issue tokens.
- The author-centric analysis primarily uses clean_data.json for referring to the To, CC, and From fields used to used to generate a width height table for the authors which is a representation of the number of total and new authors in a thread aggregated at a given generation.
- Community detection algorithms are used to find the clustering and modularity coefficients across timescales, and associate relevant labels for communities and the authors belonging to them through text mining. 
- Dendrograms, which are tree diagrams used to show the arrangement of clusters identified by the hierarchical clustering algorithms.
- The keywords pertaining to each author was extracted after the tokenization and lemmatization of the mails.
To estimate user activity on an online community, 24 hours of the day are divided into 48 bins which contain the number of messages sent in an interval of 30 minutes. This information is used to plot a heat map to show weekly message activity.
 