Effective Sample Size (ESS) represents the number of unrelated samples. If you sample often, you will end up getting related samples. But for a good model, you need unrelated samples. Thus we model how many sequential samples you need to look at in order to get independent values: this interval is called the auto correlation time. From that we can calculate how many intervals we have in all the samples, which is equivalent to the number of unrelated samples, i.e. the effective sample size.

We calculate ESS for all the traces, and take the most conservative of them all as a measure of the progress of the run. The only exception is the number of mutations: it is not a continuous variable, and thus has very few possible values, which may distort the effective sample size.  

The meter is based on the following thresholds:
* Fewer than 15 effective samples is mostly unusable. 
* Between 15 and 99 effective samples is suitable for initial explorations. In this phase you may detect errors in your data. 
* Between 100 and 199 effective samples is quite robust. 
* 200 or more effective samples is most likely publication ready.

