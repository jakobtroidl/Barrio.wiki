The spec.json file allows adjusting the visualizations and settings to the individual needs of the user. Here's an overview of the design space. 

***

### Scatterplot
```json
{
   "name": "scatter-plot",
   "header": "add header name here",
   "x-axis": {
     "label": "blabla",
     "attribute": [ "mito-min-distance-to-cell", "syn-volume", "syn-surface-area", "mito-volume", "mito-surface-area", "syn-close-mitos",
                    "mito-spine-coverage", "mito-surface-closer-than-threshold"]
   },
   "y-axis": {
     "label": "blabla",
     "attribute": [ "mito-min-distance-to-cell", "syn-volume", "syn-surface-area", "mito-volume", "mito-surface-area", "syn-close-mitos",
                    "mito-spine-coverage", "mito-surface-closer-than-threshold"]
   },
   "params": ["fixed", "adjustable"]
}
```

***

### Distance Tree
```json
{
   "name": "distance-tree",
   "header": "add header name here",
   "x-axis": {
     "label": "blabla",
     "attribute": ["mito-synapse-distance"]
   },
   "params": ["related-synapses", "surrounding-synapses"]
}
```
**fixed:** displays only synapses that belong to the mitochondrion cell

**adjustable:** synapses that not belong to the mitochondrions cell are also taken into account. A threshold distance is adjustable using a slider


***

### Bar Chart
```json
{
   "name": "bar-chart",
   "header": "add header name here",
   "y-axis": {
     "label": "blabla",
     "attribute": ["mito-synapse-distance"]
   },
   "params": ["fixed", "adjustable"]
}
```
**fixed:** displays only synapses that belong to the mitochondrion cell

**adjustable:** synapses that not belong to the mitochondrions cell are also taken into account. A threshold distance is adjustable using a slider

***

### Distance - Matrix
```json
{
   "name": "distance-matrix",
   "header": "add header name here",
   "x-axis": {
     "label": "blabla",
     "attribute": ["mito-synapse-distance"]
   },
   "params": ["fixed", "adjustable"]
}
```
**fixed:** displays only synapses that belong to the mitochondrion cell

**adjustable:** synapses that not belong to the mitochondrions cell are also taken into account. A threshold distance is adjustable using a slider


***
### Histogram
```json
{
   "name": "histogram",
   "header": "add header name here",
   "x-axis": {
     "label": "blabla",
     "attribute": ["mito-cell-distance"]
   },
   "params": ["fixed", "adjustable"]
}
```
**fixed:** number of bins in the histogram is fixed

**adjustable:** number of bins in the histogram can be adjusted through a slider in the UI

***

### Histogram
```json
{
   "name": "histogram",
   "header": "add header name here",
   "x-axis": {
     "label": "blabla",
     "attribute": ["mito-cell-distance"]
   },
   "params": ["fixed", "adjustable"]
}
```
**fixed:** number of bins in the histogram is fixed

**adjustable:** number of bins in the histogram can be adjusted through a slider in the UI

***


### Neurite Abstraction 1 (TODO)
```json
{
   "name": "histogram",
   "header": "add header name here",
   "x-axis": {
     "label": "blabla",
     "attribute": ["mito-cell-distance"]
   },
   "params": ["fixed", "adjustable"]
}
```
**fixed:** number of bins in the histogram is fixed

**adjustable:** number of bins in the histogram can be adjusted through a slider in the UI

***

### Neurite Abstraction 2 (TODO)
```json
{
   "name": "histogram",
   "header": "add header name here",
   "x-axis": {
     "label": "blabla",
     "attribute": ["mito-cell-distance"]
   },
   "params": ["fixed", "adjustable"]
}
```
**fixed:** number of bins in the histogram is fixed

**adjustable:** number of bins in the histogram can be adjusted through a slider in the UI

***


