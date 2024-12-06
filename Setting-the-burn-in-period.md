To understand the "burn in" period, it's important to place it in the context of how Delphy works. This explanation is simplified for clarity. 

The principle behind a Delphy run is that it takes a phylogenetic tree and then makes millions of little adjustments to it. These adjustments tend to be improvements, so the resulting tree gets better over time. Every once in a while, Delphy takes a snapshot of the tree. It then compares these snapshots looking for common traits, and from them shared characteristics it creates the Maximum Clade Credibility (MCC) tree. The MCC is basically a summary of all the sampled trees generated during the run. 

![Video of the run screen from Delphy: onscreen are two phylogenetic trees, a blue one on the left and black on the right. The black one is larger and is labeled "Maximum Clade Credibility (MCC) Tree". Beneath the blue one is a slider. As the mouse is dragged along the slider, the blue tree is replaced by another tree of a different shape. These blue trees represent the samples taken during a Delphy run.](https://github.com/user-attachments/assets/2f985ab4-8773-40be-b45d-d3465db212b1)

*scrubbing through the sampled trees in Delphy, next to the MCC summary tree*


As the run progresses, the quality of the tree eventually evens out. Delphy continues making little adjustments, which now create variations of the tree that are all roughly as good as the rest. With the quality of the trees reaching a plateau, we want to remove the trees that aren't as good. Those are the ones from the beginning of the run, and this is what we are referring to as the "burn in" period. 

Put another way, the burn in period is the set of sampled trees from the very beginning of the run to the point where the quality levels out. We want to exclude the trees in the burn in period. 

How can you tell when the burn in period ends? To answer that, Delphy collects statistics on the samples as the run progresses. They are displayed in a stack of charts on the right side of the page. By looking at them, you can see that there were dramatic changes early in the run, and they level out by the time a quarter of the run has passed. Here's an example:

<img width="411" alt="Screen shot from the right side of the Delphy run screen: five charts each showing a time series in blue. The charts are labeled 'Number of Mutations', 'ln(Posterior)', 'Mutation Rate μ', 'Total Evolutionary time', and 'DoublingTime'. Each time series has a  steep incline or decline on far left side, after which it stays within a well-defined range." src="https://github.com/user-attachments/assets/38df87de-0bdc-4864-8376-f689026fce68">

*An example of the traces taken from the sampled trees during a Delphy run.*

We want to set the burn in period to end at the point where all those lines plateau. It's a judgement call as to when the precise point is. Delphy will make a good guess that's safe to use, but if you want to set it yourself, you can click on one of the histograms at the point where you want the burn in period to end. You can also rescale the charts to data that you are using by checking the "Hide burn in" option. In the example video below, you can see how setting the burn in period updates the MCC tree, and clicking the "Hide burn in" lets you see the detail in the series charts. 

![Video of the run screen in Delphy: on the left side of the page are five time series, stacked vertically. As the user clicks on one chart, a gray vertical appears at that position, spanning from the top of the chart to the bottom. A similar line appears at the same position in all five charts. This sets the end of the burn in period. Above the charts is a checkbox labeled "Hide burn in". Upon checking that box, each time series is updated: the segment to the left of the burn in line are removed, and the remaining part of the series is rescaled to the height of the chart for better legibility.](https://github.com/user-attachments/assets/ab98ebfe-1cd3-4c25-a1ae-8b2cfa5cf565)


