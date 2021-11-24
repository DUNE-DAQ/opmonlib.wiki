The current infrastructure allows the developers to implement whatever metric they can think of: this is all good and fair as long as the metric is supposed to be used for development and bug hunting and not for monitoring. 
Yet eventually the metrics will be used by non-developer users and organised via grafana dashboards. 
To make the information easy to digest via the dashboards this is a list of good practices with examples on how to organise things in the best way. 

## Important observation

Before diving into the good practices it's important to make an observation. 
For each point on a grafana plot there is not a single value obtained from a single `get_info()` call. 
In general, a number of `get_info()` calls is aggregated together in order to  construct a single point in a plot. 
The aggregation can be done in time intervals, or across the many metrics published by different applications or DAQModules or in many other non-trivial ways.
The metric text output guarantees that you will see an entry for every time `get_info()` is called. 
Although grafana can be configured in a similar way, it's usually not the case, nor it's in best practice for the monitoring. 

# Good practices

* **Keep it simple**. High level code can do all the transformations that are necessary to the metrics. Since the high level code has access to more information than the low level code it's usually best to leave complicated operations to high level code and to keep the low level code simple and easy to maintain. Also, simple metrics are easier to understand for a user: eventually a user will have to look at hundreds of metrics, they **need** to be intuitive.
* **Avoid run related values**. The DAQ module has the choice to decide whether a metric is related to the whole run (e.g. bytes sent in the run) or to the short time interval between `get_info()` calls. When a metric is run-related it means that for each point of a time series, the last point contains the information from the previous points of the time series. On the other hand quantities related to the `get_info()` call cycle, are independent from each other can they be combined more easily with their previous values in the time series. So information which is related to a single `get_info()` cycle is easier to manipulate and should be preferred. 
The typical case is a run-related counter that keeps counting and it grows across the run. If plotted in a graph, eventually the value increment with respect to the current value will be so little that the plot will become useless as the user will simply see a growing straight line. Variation of the growth will become imperceptible and will render pointless the metric. 
An exception to this rules are error counters: errors counters can be left run-related as having the information at the end of the run of the total errors is probably more useful than the frequencies of the error. 
* **Invariance under frequency** of the `get_info()` cycle or the collection interval.  When defining a metric it's important to keep in mind that its rendering on a dashboard should report an information in a way which is independent from how often `get_into()` is called or how many `get_info()` calls are used to construct a point in the final plot: these things are not under the control of the DAQ developer and they can change, even at run time. Yet the final reported value cannot change just by changing a time interval or the user will be confused. 
* Consider **how the metric will scale** according to configuration. Most likely, every DAQModule is used more than once in a single DAQ partition. Each module constructs its own metric and eventually the dashboard will aggregate them together: it's possible to display each single value from each module, but it's hardly a useful way as the user would be overwhelmed. When deciding which metric to implement to monitor a specific aspect of your DAQModule, please consider an effective cumulative plot that can display the relevant information and design your metric accordingly.


# Some typical examples

* **Rates**. We are writing a system that moves data around so rates are the most common type of information to be displayed. They are easy to understand for an inexperience user: if system is stable a rate will look like an horizontal line in a plot and variations will be immediately visible. Rates are also easy to compare with other DAQModules doing the same thing. The best way to implement a rate is to just have simple counters that reset at every `get_info()` call. Then, via the _dashboard_, the counters will be accumulated and turned into a rate with a time derivative.
* **Absolute counters**. Some counters are expected to be plotted in a table, something like ![](https://user-images.githubusercontent.com/31312964/143276812-093a1267-e51d-467c-8c88-c94d3cba7274.png) 
then run-related counters are preferable as less operations are required on the dashboard level.
