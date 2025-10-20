## Add Graphs to Full Stats Page**

### **Overview**

This stage introduces a graphical view of journey data on the Full Stats page.  
 Users will be able to toggle between **Figures** (current layout) and **Graph** view.  
 In Graph view, users can select which journey fields to plot on the **X** and **Y axes**, along with a **date range** filter.

---

### **Step 1 – UI Enhancements**

#### **Goal**

Update the Full Stats page layout to include new dropdowns and a graph panel, with logic to hide or show elements depending on the selected view.

#### **Changes**

* **Add new input controls:**  
  * **Stats View:** dropdown → options: `Figures`, `Graph`  
  * **X Axis:** dropdown → populated with journey fields (e.g. `Date`, `Distance`, `Duration`, `Average Speed`, `Consumption`, `Cost`)  
  * **Y Axis:** same as above  
  * **Start Date / End Date:** (already exists)

* **Add graph panel:**  
  * `<canvas id="statsGraph"></canvas>` inside a `<div id="graphPanel">`.  
  * Hidden by default unless `Stats View = Graph`.

#### **Logic**

* When **Stats View \= Figures**, show the existing stats display, hide the graph panel.  
* When **Stats View \= Graph**, hide the figures display and show:  
  * X Axis / Y Axis selectors  
  * Date range pickers  
  * Graph panel

#### **Frontend additions**

* Add event listeners for dropdown changes.  
* Add logic to toggle visibility of panels.  
* Use consistent CSS styling with the rest of the app (same `.stats` card style).

### **Step 2 – Backend Graph Data Endpoint**

#### **Goal**

Provide data suitable for charting based on user-selected axes and date range.

#### **Endpoint**

`GET /api/stats/graph/:username?xAxis=\<field\>\&yAxis=\<field\>\&start=\<date\>\&end=\<date\>`

#### **Functionality**

1. Validate inputs and map the axis fields to actual database keys.  
2. Convert date strings to `Date` objects and build a `$match` query:

```js
{ user: username, dateTime: { $gte: startDate, $lte: endDate } }
```

3. 

Return an array of journey objects including only the requested fields:

``` js
{ x: "$<xAxisField>", y: "$<yAxisField>" }
```

4. Sort by the X-axis field for clean chart plotting.  
5. Response format:

``` json
{
  "data": [
    { "x": "2025-10-01", "y": 12.4 },
    { "x": "2025-10-02", "y": 14.1 },
    ...
  ]
}

```

---

### **Step 3 – Frontend Graph Rendering**

#### **Goal**

Display the chart dynamically based on user selections and fetched data.

#### **Changes**

* When the user clicks **“View Graph”** (or on selection change):  
  1. Collect X Axis, Y Axis, Start, and End values.  
  2. Call the new `/api/stats/graph/:username` endpoint.  
  3. Parse returned data into arrays:

``` js
const labels = data.map(d => d.x);
const values = data.map(d => d.y);

```

  4. Render with Chart.js using a line or scatter plot:  
     * If X Axis \= Date → line chart.  
     * If X Axis or Y Axis are numerical (e.g. distance vs consumption) → scatter chart.

#### **Example Visualization Logic**

``` js
new Chart(ctx, {
  type: xAxis === 'Date' ? 'line' : 'scatter',
  data: {
    labels,
    datasets: [{
      label: `${yAxis} vs ${xAxis}`,
      data: data.map(d => ({ x: d.x, y: d.y })),
      borderColor: '#0d84e8',
      backgroundColor: '#0d84e820',
      pointRadius: 3
    }]
  },
  options: {
    scales: { x: { title: { text: xAxis, display: true } },
              y: { title: { text: yAxis, display: true } } }
  }
});

```