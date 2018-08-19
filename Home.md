# Notes
For now this wiki will be general notes and ideas.  Structure will come later as needed!

## Future blogs

* Shiny reactivity easiest when all app state can be captured by UI (i.e. UI change -> changed state -> reactives that respond).  
  * DON'T SAVE STATE IN SERVER!!
  * Example: All inputs should correspond to only ONE aspect of state (i.e. do not reuse). Aesthetic inputs for each layer should be unique.
  * Include use of reactive values
* How debugging corresponds to execution scheduling and flushing.  Invalidation step not captured (inputs -> outputs), but flushing DOES get captured (outputs -> inputs).  Create a reprex for this.
* Big pitfall to debugging: isolate your debugging code, or the act of observing changes the system (see "observer effect")
* Persistent inputs (see reprex) 
* Input changes from JS -> R via onInputChange occur AFTER all reactivity complete (makes sense - reactivity is already flushing previous input changes) [See [here](https://shiny.rstudio.com/articles/communicating-with-js.html) and _look for article on this_)

## Wireframing
Currently choosing between the following wireframing tools:
* [Moqups](https://moqups.com/)
* [Axure](http://www.axure.com/)

## Main UI structure
I would like the structure/UI of the program to follow in some sense the data life cycle.  In other words, the data should take center stage somehow with best practices built in.  One idea:  should tabs follow the [R for Data Science](http://r4ds.had.co.nz/introduction.html#what-you-will-learn) life cycle?
![Data Life Cycle](http://r4ds.had.co.nz/diagrams/data-science.png)

Would it be possible to have a D3 graph layout that represents intermediate steps of data pipes that correspond to dplyr verbs?  Could be cool to be able to, at any time, view and analyze intermediate steps (even though the whole point of pipes is to NOT need to store intermediate steps).  Great for education, I think, though.

### Dashboard layout

Implementing [gridstack.js](https://github.com/serenity-r/gridstackr) in R.  This is a lightweight layout engine for resizable dashboard layouts.  It DOES NOT include any [configurable handlers](https://github.com/troolee/gridstack.js/issues/108), except for resize - e.g. buttons such as close or move would be nice.  Move is important, as right now the entire element is clickable for moving.  This makes the element non-interactive if it contains code for an interactive plot.  Thus, implementing a move button would be a nice fix for this, i.e. you can only click-and-drag the element when cursor is over this icon.

I would like this to look as close as possible to the default flexdashboard look.  Borrow some of the CSS??

### The Concord Consortium
Great community of educators creating apps for mainly K-12 [[link](https://concord.org/)].  Of particular relevance is [CODAP](https://concord.org/projects/codap).  Check out their [invitation to participate in the community](https://concord.org/projects/codap#cc1), which includes info on software development.

[Embedding a simulation](https://concord.org/publications/newsletter/2015-spring/embedding-simulation-codap)

## R-Commander 2.0
Right now, Radiant uses its own functions for visualize.  It would be great for BioRadiant to be able to show base R or other package formats for data munging and visualization (e.g. dplyr, tidyr, ggplot2, lattics, etc.)

## Data
Right now, I'm thinking of a main Data tab that contains the following sub-tabs:
* Info:  This would contain a rendered Markdown that includes a description, variables in the data (w/ description), and citation/URL.  Essentially, human-readable metadata that can also include setup for a problem space.
* Summary:  Some automatic summary information on the data (see [skimr](https://github.com/ropenscilabs/skimr) package).  **Tangent**:  Check out all the awesome packages from [rOpenSci Unconf 2017](http://unconf17.ropensci.org/): https://ropenscilabs.github.io/runconf17-projects/
* View:  Data table view, with filtering.  Would be great to be able to apply filter and select operations here.

### How to visualize the Grammar of Data Manipulation (dplyr)

#### group_by
[DataTables (JavaScript only right now?)](https://datatables.net/extensions/rowgroup/)

CODAP has an interesting way of visualizing this:
![CODAP](https://github.com/serenity-r/docs/blob/gh-pages/images/CODAP_groupby.gif) 

### Cool Data Vizualization sites

[Show Me Shiny](https://www.showmeshiny.com/r-graph-catalog/)
* easyplot
* ggplot2 live
* [R Graph Catalog](http://shinyapps.stat.ubc.ca/r-graph-catalog/)
* GGPLOT2 THEME BUILDER
* Visualizing GGPLOT2
* ggplot my data

## Possible issues for future

[Plot zooming woes](https://github.com/rstudio/shiny/issues/781)

## Applications

### NetLogo integration

Handle NetLogo output from BehaviorSpace simulations.  For example, parse header of NetLogo output into Info area of data.
* [RNetLogo: Use NetLogo within R](http://rnetlogo.r-forge.r-project.org/)
  * [Article](https://www.jstatsoft.org/article/view/v058i02)
* NetLogo extensions: Use R within NetLogo
  * [NetLogo-Rserv-Extension](http://rserve-ext.sourceforge.net/): Recommend with RNetLogo.  
  * [NetLogo-R-Extension](http://r-ext.sourceforge.net/)

### Other Software for inspiration

* [KBase](http://kbase.us/): A collaborative, open environment for systems biology of plants, microbes and their communities

### Other

* Integrate Whitlock & Schluter data and examples.  
* Have simple spatial plotting capability using Leaflet for summer workshop.  Important application for BIRDD.
* Kam student Bioinformatics example.
* Interactive documents that can show student interactive results (e.g. students inputing their own calculations on samples, class polls, etc.)
