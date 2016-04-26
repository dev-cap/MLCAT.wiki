# Statistics on Discussion Threads
1. Width-Height Table for Threads
The width height table is a representation of the number of nodes in the graph that have a given height and a given number of children in a tabular form. The wh_table_threads.py module generates a width height table for the authors graph and saves it as a CSV file.
![Width Height Table for Threads](https://github.com/prasadtalasila/MailingListParser/blob/master/data/graphs/wh_table_threads.png)																												

2. A typical discussion thread can span 3 generations (with 1 Standard Deviation(s)) and 2 authors participating (with 0.5 Standard Deviation(s)) in the discussion. The following are the 95th and 99th percentile thread lengths:
Ignoring threads of zero length:
95th Percentile Thread Length: 2167074.0 secs = 601.96 hrs (Around 25 days)
99th Percentile Thread Length: 4337962.0 secs = 1204.99 hrs (Around 50 days)

Including threads of zero length:
95th Percentile Thread Length: 1637235.0 secs = 454.79 hrs (Around 19 days)
99th Percentile Thread Length: 3751842.0 secs = 1042.18 hrs (Around 43 days)

Thus, by ignoring the threads that are zero seconds long, it takes 25 days for 95% of the threads in the LKML to end and double that amount for 99% of the threads to end.

![Thread Inter-Arrival Times Histogram](https://github.com/prasadtalasila/MailingListParser/blob/master/data/graphs/Inter_arrival_times_hist.png)

# Statistics on Author Graphs
1. Width Height Table for the Author Interaction Graph
The width height table for the authors is a representation of the number of total and new authors in a thread aggregated at a given generation.
![Width Height Table for the Author Interaction Graph](https://github.com/prasadtalasila/MailingListParser/blob/master/data/graphs/wh_table_authors.png)

2. Participant-Size Table
The participant_size table is a series between the number of mails in a thread and the corresponding number of authors who have participated in that thread. The first twenty entries of this table is given below:
![Participant Size Table](https://github.com/prasadtalasila/MailingListParser/blob/master/data/graphs/participant_size_table.png)