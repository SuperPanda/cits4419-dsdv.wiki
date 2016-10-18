# The Objective

The following is a list of tasks that you have to implement for each of the protocols. The performance comparisons should be done for three mobilities, 1m/sec, 10m/sec and 20m/sec. The density of nodes should be 50 nodes in an area of 1500X1500 meters. The number of sources for CBR traffic should be 10, 20 and 30 nodes. The mobility model should be the random way point mobility model. By performance we mean throughput of a protocol.

* Compare the performance of the existing DSDV protocol and a modified protocol in which each node sends only full updates.
* Introduce 5, 10 and 15 nodes that do not send any updates. Compare the performance with the original protocol in each case.
* Delete a column randomly from the routing table with probabilities p=0.4, 0.5 and 0.6 and compare the performance with the original protocol.
* Compare the performance of the existing DSDV protocol and a modified protocol in which all sequence numbers are ignored. In other words, every update of the routing table is accepted irrespective of its sequence number.
