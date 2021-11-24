The current infrastructure allows the developers to implement whatever metric they can think of: this is all good and fair as long as the metric is supposed to be used for development and bug hunting and not for monitoring. 
Yet eventually the metrics will be used by non-developer users and organised via grafana dashboards. 
To make the information easy to digest via the dashboards this is a list of good practices with examples on how to organise things in the best way. 

# Good practices

* **Keep it simple**. High level code can do all the transformations that are necessary to to the metrics and having access to more information than the low level code it's usually best to let it do complicated operations and to keep the low level code simple and easy to maintain. Also, simple metrics are easier to understand for a user: eventually a user will have to look at hundreds of metrics, they **need** to be intuitive.
* **Avoid run related values**. The DAQ module has the choice to decide whether a metric is related to the whole run (e.g. bytes sent in the run) or to the short time interval between `get_info()` calls. When a metric is run-related it has to contain the information from the previous point of the time series, plus whatever changed in the last time interval. On the other hand quantities related to the `get_info()` call cycle, are independent from each other can they be combined more easily with their previous values in the time series. 
The typical case is run-related counter: it grows across the run. If plotted in a graph, eventually the value increment with respect to the current value will be so little that the plot will become useless as the user will simply see growing straight line. Variation of the growth will become imperceptible and will render pointless the metric. 
An exception to this rules are error counters.
* **Invariance under frequency**
* Consider **how the metric will scale** according to configuration


# Some typical examples

* **Rates**
* **Errors**
* **Absolute counters** 