# Common Graph Component
This components are build using [Plotly.JS](https://www.npmjs.com/package/plotly.js). The implementation of this components are required for maintaining uniformity across all the projects.

## Dependencies
1. PlotlyJS - [https://www.npmjs.com/package/plotly.js](https://www.npmjs.com/package/plotly.js)


### Step for installation of PlotlyJS and other requirements for the first time

Step 1:
Install Packages
```sh
npm i --save plotly.js-dist-min plotly.js
```
Step 2:
Add to *scripts* in **Angular.json** file

```
"scripts": ["node_modules/plotly.js/dist/plotly.min.js"]
```

Step 3: Declare **Plotly** in the required components at the beginning
```
declare let Plotly: any;
```

Step 4: Make a **plotlyIcon.ts** file for saving and importing icons for additional features

```

```

Step 5: Import **plotlyIcon.ts** file in the required components
```javascript
import * as plotlyicons from '../plotlyIcons';
```
And use that as follows

```
icon: plotlyicons.icons['barchart'] 
icon: plotlyicons.icons['linechart']
icon: plotlyicons.icons['fullscreen']
icon: plotlyicons.icons['textshowhide']
```

### Implementation Process

As we have two type of graphs to implement, so we have two components here in our project -

``
1.Stacked Bar Graph - For showing of three shift division vertically (monthly representation)
``

``
2.Line Graph - For the representation of daily data with segregated shift portion horizontally
``

Both of these components are required to be implemented inside a parent component from where the relevant datas will be passed to these element as HTML attributes to respective selectors.

#### Bar Graph Component
```html
<div id="bar-graph">
     <app-bar-graph 
           [data]="barGraphData['y']" 
           [date]="barGraphData['x']" 
           elementId="bar-graph" 
           [unit]="graphUnit"
           filterType="monthly" 
           graphTitle="Total Energy Meter Consumption">
     </app-bar-graph>
</div>
```
Details of the attribute are as follows -
* **data [array]** - *For passing the y-axis data.*
* **date [array]** - *For passing date which is required to be plotted on x-axis.*
* **elementId [string]** - *This is the element id of the container element containing this component, where the Plotly will plot the graph.*
* **unit [string]** - *This is the unit of the data plotted on the y-axis of the graph.*

* **filterType [string]** - *This is the type of filter for determining **daily** or **monthly**.*

* **graphTitle [string]** - *This is for adding the graph title required for showing in fullscreen mode.*

#### Line Graph Component
```html
<div id="line-graph">
     <app-line-graph 
           [data]="lineGraphData['y']" 
           [date]="lineGraphData['x']" 
           showBarGraph="false"
           elementId="line-graph" 
           [unit]="graphUnit"
           graphTitle="Total Energy Meter Consumption">
    </app-line-graph>
</div>
```

Details of the attribute are as follows -
* **data [array]** - *For passing the y-axis data.*
* **date [array]** - *For passing date which is required to be plotted on x-axis.*
* **showBarGraph [string]** - *For showing / hiding bar graph. (It will be "false")*
* **elementId [string]** - *This is the element id of the container element containing this component, where the Plotly will plot the graph.*
* **unit [string]** - *This is the unit of the data plotted on the y-axis of the graph.*

* **graphTitle [string]** - *This is for adding the graph title required for showing in fullscreen mode.*


### Setting height of the graph

The height is required to be set at the beginning. This height will be based on the individual project requirements.

```javascript
export class BarGraphComponent implements OnInit {
   width: any = screen.width;
   heightVal: any;
   ...
   ...

   constructor() {
      this.width = screen.width;
   }

   ngOnInit(): void {
      this.renderGraph();
   }

   renderGraph() {
       if (this.width <= 380) {
           this.heightVal = 250;
       } else if (this.width >= 381 && this.width <= 800) {
           this.heightVal = 280;
       } else if (this.width >= 1000 && this.width <= 1800) {
           this.heightVal = 150; 
       } else {
           this.heightVal = 200;
       }
    ...
    ...
```

### Fallback condition

> When there is no data or at the time of loading of next data, we need to pass blank array for rendering the fallback layout on the plot area.

```javascript
/*At the time of loading data*/
     this.service.toggleLoader(true); //turning the loader on
     this.barGraphData = []; //assigning blank array to render fallback layout
     this.service.backendMocker(type, 'dataset2').then(result => {
          if(result['x'].length > 0 && result['y'].length > 0){
               this.barGraphData = result;
               this.service.toggleLoader(false); //turning the loader off
          } else {
               this.barGraphData = []; //assigning blank array to render fallback layout
          }
     })

```

* #### Git Repository - [https://github.com/as922473-ttl/common-graph-component](https://github.com/as922473-ttl/common-graph-component)

* #### Demo Link 



