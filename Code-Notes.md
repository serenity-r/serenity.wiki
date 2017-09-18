## Code Organization

### How does a Shiny app get bundled in an R package? 

#### Option 1 (current)

Create files `ui.R` (with function `ui`) and `server.R` (with function `server`) in `/R`.  Within the `serenity` function, call
```r
shiny::shinyApp(ui = ui(), server = server)
```

This is based on the following article:  
* [Save your app as a function](https://shiny.rstudio.com/articles/function.html).  This is a little dated (JUL 2014), but it states
> **Easy to share** - you can share your apps with other R users just as you would share functions. For example, you can put your apps in an R package very easily.

I prefer this method over Option 2 below as _all of the R code is in the `/R` directory_.  Also, there was some confusion on how functions from `/R` needed to be exported for use in `/inst/app`.  More specifically, there was some difficulty getting `shinydashboard` to load.  Am I missing something?  Probably.  Waiting for the real reason why I have to use Option 2...

#### Option 2 (Radiant uses this)

* Put all functions that support the application in `/R`, as well as the file `serenity.R` that has the function `serenity` given by
```r
serenity <- function() {
  message("Starting Serenity ...")
  if (!"package:serenity" %in% search()) {
    if (!suppressMessages(require(serenity)))
      stop("Calling serenity start function but serenity is not installed.")
  }
  shiny::runApp(system.file("app", package = "serenity"), launch.browser = TRUE)
}
```
* Put all Shiny relevant files (such as `ui.R`, `server.R`, and `global.R`) in `/inst/app`.

**Note**:  You must `export` the functions from `/R` in order for code in the `/inst/app` directory to use it!!

This organization is based on the following articles:
* [Supplementing your R package with a Shiny app - Dean Attali](http://deanattali.com/2015/04/21/r-package-shiny-app/):  While this says _supplementing_, the general code organization is the same as recommended in the next bullet point Stack Overflow question:
* [developing shiny app as a package and deploying it to shiny server](https://stackoverflow.com/questions/37830819/developing-shiny-app-as-a-package-and-deploying-it-to-shiny-server)

## File I/O

**Issue**:  Attempting to use `shinyFiles` package for access to server files.  However, UI for the data upload is managed using a `renderUI` command on the server, which is known to cause problems with `shinyFiles`:  https://github.com/thomasp85/shinyFiles/issues/25.  

In `/inst/app/tools/data/manage_ui.R`:

```
output$ui_Manage <- renderUI(... uiOutput('ui_fileUpload') ...)
```

leads to

```
output$ui_fileUpload <- renderUI(... fileInput('uploadfile', ...) ...)
```

leads to

```
observeEvent(input$uploadfile, {... loadUserData(...) ...}
```

leads to in `/inst/app/tools/data/manage.R`

```
loadUserData <- function(...load...readRDS...feather::feather...loadcsv...)
```

## Serenity State 

This conversation in [jcheng5/shiny-resume](https://github.com/jcheng5/shiny-resume) helps to explain the difference between Radiant state sharing and bookmarking in Shiny:  https://github.com/jcheng5/shiny-resume/pull/1

### Shiny Bookmarking
* [Introducing bookmarkable state for shiny – RStudio](https://www.rstudio.com/resources/webinars/introducing-bookmarkable-state-for-shiny/) [Video]
* [Shiny - Bookmarking state](https://shiny.rstudio.com/articles/bookmarking-state.html) [Article]
* [Shiny - Bookmarking and modules](https://shiny.rstudio.com/articles/bookmarking-modules.html) [Article]
* [Advanced bookmarking](https://shiny.rstudio.com/articles/advanced-bookmarking.html) [Article]

## File IO

Plan:  For loading, create wrapper by replacing `fileInput` with `serenityFileInput`.  This function would call `fileInput` if `storage_location` is `client`, and `shinyFilesButton` if `storage_location` is `server`.  For saving, possibly create wrapper for `downloadLink` and `downloadButton` for UI.  What about `downloadHandler` for server????  <shrug>  Let's do load first...

| Client [fileInput()] | Server [shinyFilesExample()] |
| ----------- | ------------------- |
| inputId     | id |
| label       | label | 
| multiple    | multiple |

## Javascript and R

* [js: Tools for Working with JavaScript in R](https://cran.r-project.org/web/packages/js/index.html)
* [V8: Embedded JavaScript Engine for R](https://cran.r-project.org/web/packages/V8/index.html)

## Icons

* Currently using base64 encoded icons
  * [Encoder that works](http://www.mobilefish.com/services/base64/base64.php)
* Important links:
  * [SVG vs fonts](https://css-tricks.com/icon-fonts-vs-svg/)
  * [Font awesome in SVG](https://github.com/ivanvotti/font-awesome-svg)
  * [Optimizing SVG: Part 1](https://css-tricks.com/probably-dont-base64-svg/)
  * [Optimizing SVG: Part 2](https://codepen.io/tigt/post/optimizing-svgs-in-data-uris)