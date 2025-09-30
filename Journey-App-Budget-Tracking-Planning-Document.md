# Journey App Budget Tracking Planning Document

* Let users set and track fuel cost budgets over different time ranges (daily to yearly).  
* Provide **visual feedback** (line graph) and **textual insights** (over/under budget statements).  
* Fit naturally into existing app structure (settings \+ home screen stats/insights).

## **Settings Page Enhancements**

* **New toggle**: Enable/disable budget tracking.  
* **Budget range selector**: Dropdown or segmented control (Daily, Weekly, Monthly, Quarterly, Yearly).  
* **Budget amount input**: Numeric \+ currency.  
* Store in user profile (backend DB) so it persists across sessions and devices.

## **Cost Calculation**

* For each journey: journeyCost \= fuelUsedL \* costPerLitre (already stored in your DB).  
* Budgets aggregate cost across journeys within the active period.

## **Backend Changes**

* Extend the `summary` or create a new `budgetSummary` endpoint:  
  * Input: `username`, `budgetRange`, `budgetAmount`.  
  * Process:  
    * Fetch all journeys in the relevant range(s).  
    * Aggregate total cost by each interval (day/week/month/etc).  
    * Compare against budget amount.

## **Frontend Changes**

* Home Screen – Budget Card:  
  * Line graph (time \= x axis, cost \= y axis).  
  * Horizontal line representing budget limit.  
  * Areas above line \= red, below line \= green.  
  * Text labels: “X under budget for this week”, “Y over budget for this month”, etc.  
  * Different tabs for each range’s graph within the budget card

<img width="447" height="271" alt="image" src="https://github.com/user-attachments/assets/2565c2a6-3aa9-4519-ae42-00d2374e7d88" />

* Insights Tie-In:  
  * When budget tracking is enabled, include budget status in insights panel.

## **Budget Range Definition**

### Daily

* Period: last 24 hours.  
* Reset: rolls continuously (always “yesterday to today”).  
* Calculation: sum of journeys where `date >= today`.

### Weekly

* Period: rolling 7 days.  
* Reset: rolls continuously (not locked to calendar weeks).  
* Calculation: sum of journeys in the last 7 days.

### Monthly

* Period: fixed (user sets refresh date, e.g. 25th of the month).  
* Reset: on chosen day each month.  
* Calculation: sum of journeys since last reset date.

### Quarterly

* Period: fixed (Jan–Mar, Apr–Jun, Jul–Sep, Oct–Dec).  
* Reset: automatically on 1st of Jan, Apr, Jul, Oct.  
* Calculation: sum of journeys in current quarter.

### Yearly

* Period: Jan 1 → Dec 31\.  
* Reset: every January 1st.  
* Calculation: sum of journeys in the year.

