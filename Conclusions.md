1. A typical discussion thread can span 3 generations (with 1 Standard Deviation(s)) and 2 authors participating (with 0.5 Standard Deviation(s)) in the discussion. The following are the 95th and 99th percentile thread lengths:
Ignoring threads of zero length:
95th Percentile Thread Length: 2167074.0 secs = 601.96 hrs (Around 25 days)
99th Percentile Thread Length: 4337962.0 secs = 1204.99 hrs (Around 50 days)

Including threads of zero length:
95th Percentile Thread Length: 1637235.0 secs = 454.79 hrs (Around 19 days)
99th Percentile Thread Length: 3751842.0 secs = 1042.18 hrs (Around 43 days)

Thus, by ignoring the threads that are zero seconds long, it takes 25 days for 95% of the threads in the LKML to end and double that amount for 99% of the threads to end.

![Thread Inter-Arrival Times Histogram](https://github.com/prasadtalasila/MailingListParser/blob/master/data/graphs/Inter_arrival_times_hist.png)

2. For discussions that happen slowly in time, authors arrive slowly and the discussion spans many generations. In contrast, for discussions that end quickly (non-singular) in time, authors arrive quickly and the discussion ends within a few generations. This difference in the temporal characteristics of the authors can be attributed to the type of the topic. For popular topics, authors come in quickly from many sources whereas for specialized topics help trickles in slowly over time leading to a _skinny_ and long thread.
