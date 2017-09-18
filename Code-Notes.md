## Code Organization

* Code in `R/` is exported.  Code in `inst/app` is internal.
* The `R/aaa.R` file contains _most_ `@import` and `@importFrom` roxygen commands.
* The package `serenity.data` contains _most_ of the code for base Serenity.  

## TOC
* [Global Options](#global-options)
* [File I/O](#file-io)
* [Debugging](#debugging)
* [Serenity State](#serenity-state)
  * [Shiny Bookmarking](#shiny-bookmarking)
* [Javascript and R](#javascript-and-r)
* [Icons](#icons)

## Global Options

Global options for Serenity are stored in the global R `options()`.  These are not involved in determining the state of Serenity.  Those variables that are involved in determining state are stored in `r_state`.  To see all serenity options, use the following code:

    ops <- options()
    str(ops[grep("serenity", names(ops))])

To get the names only:

    cat(grep("serenity", names(ops), value = TRUE), sep="\n")

This gives

```
serenity.encoding
serenity.example.data
serenity.functions
serenity.help.cc
serenity.local
serenity.mathjax.path
serenity.nav_ui
serenity.path.data
serenity.shared_ui
serenity.url.list
serenity.url.patterns
serenity.versions
```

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

## Debugging

To get a [Reactive Log](https://shiny.rstudio.com/reference/shiny/latest/showReactLog.html), launch Serenity and go to R -> Code.  Execute `showReactLog()`, and a new tab will display a timeline of reactives.

## Serenity State 

This conversation in [jcheng5/shiny-resume](https://github.com/jcheng5/shiny-resume) helps to explain the difference between Serenity state sharing and bookmarking in Shiny:  https://github.com/jcheng5/shiny-resume/pull/1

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