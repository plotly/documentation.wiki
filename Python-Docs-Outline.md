Python

Getting Started
- [ ] Making your first chart
- [ ] Editing your graph in the web-app
- Advanced:
  - [ ] Dictionaries, list comprehension (spectral box plots)

Chart Types

- [ ] Line and Scatter

  - Simple
    - [x] Basic Line
    - [x] Line and Scatter (+ mode)
    - [x] Names (+ name)
    - [x] Scatter (+ Marker object)
    - [x] Line (+ Line object)
    - [x] Line + Scatter (Line + Marker)
    - [x] Maybe gallery example (Title + Layout)

    - [ ] Floating Footer: Pretty, Line Shapes, Line Symbol

  - Advanced
    - [x] Symbols
    - [x] Line Shape Options
    - [x] Line dash
    - [x] Text (hover)
    - [x] Text (shown)
    - [x] Data gaps

  - Gallery
    - [x] Gorgeous scatter (+ Layout + Real data)
    - [x] Gorgeous line (+ Layout + Real data)
    - [x] Gorgeous time series

- Bars
  - Simple
    - [x] Single
    - [x] Multiple Bars (Grouped)
    - [x] Stacked
    - [x] Horizontal
    - [x] + Marker Colors + Name

  - Advanced
    - [x] Text (Hover) + Layout
    - [x] Text (With Annotations)
    - [x] Text Angle
    - [x] Individual bar colors

  - Gallery
    - [x] Quartile bar chart (First trace has 0 opacity)
    - US Export
    - [x] Mixed bar + scatter
    - [x] Sequential color scale
    - Example that adds up to 100%: https://plot.ly/~Dreamshot/440
    - Un-toggled legend entries (visible: legendonly): https://plot.ly/~Dreamshot/440
    - https://plot.ly/~Dreamshot/113.png
    - Super minimal example: https://speakerdeck.com/cherdarchuk/remove-to-improve-the-data-ink-ratio?slide=35

- Box
  - Simple
    - [x] Basic
    - [x] Basic + Name + Color (Marker)
    - [x] Horizontal
    - [x] Underlying Data
    - [x] Grouped
    - _**Should we add horizontal grouped?**_



  - Advanced
    - [x] Outliers
    - [x] Suspected Outliers
    - [x] Mean + Standard Deviation

  - Gallery
    - ...
    - Illustrating outliers with many traces?
    - Highlighting some boxes?
    - Lines are means
    - https://plot.ly/~nsj/20/monthly-average-temperatures-at-rdu.png

- Bubble Charts
  - Simple
    - [x] Marker Size
    - [x] + Color 
    - [x] + Colorbar
    - [x] + Text

  - Advanced
    - [x] Size ref
    - [x] Size ref example #2
    - All attributes that can be lists (Symbols, Lines in Markers)

  - Gallery
    - plot.ly/~alexhp/68
    - Hans rosling

- Contours
  - Simple
    - [x] Contour(z=z)
    - [x] +X, +Y
    - [x] +Colorscale - Explain which colorscales are available

  - Advanced Contour
    - [x] Manual/custom contours: size, range,
    - [x] y0/dy??
    - [x] Data gaps

  - Advanced Styling
    - [x] Smoothing
    - [x] Heatmap w Lines
    - [x] Lines
    - [x] Custom colorscales

  - Colorbar
    - [x] Positioning
    - [x] Titles
    - [x] Size
    - [x] Colorbar Ticks

  - Gallery
    - All of the colorscales (using subplots): https://plot.ly/~chris/8523.png

  - Floating Footer
    - 2D Histogram Contour

- Area Plots
  - Simple
    - 3 Traces: tonexty, tonexty, tozeroy
    - Stacked data: https://plot.ly/~chris/9301
    - Nonstacked data? Any good examples?
    - mode="none" - no lines

  - Advanced
    - Everything in Line+Scatter's Advanced, but with fill

  - Gallery
    - Alternatives to area charts: http://darkhorseanalytics.com/blog/
    - ...

- Error Bars
  - Simple
    - Everything that we already have
  - Gallery
    - 0 width bars: https://plot.ly/~chriddyp/674/wind-speed-in-laurel-ne.png
    - ...

- Heatmaps
  - Simple
    - Basic
    - +X, +Y (numerical)
    - +X, +Y (categorical)
    - Colorscale

  - Advanced Contour
    - Manual range
    - Data gaps

  - Advanced Styling
    - Custom colorscales

  - Colorbar
    - Positioning
    - Titles
    - Size
    - Colorbar Ticks

  - Gallery
    - All of the colorscales (using subplots): https://plot.ly/~chris/8523.png

- Histograms
  - Simple
    - Basic
    - Text data
    - Horizontal
    - Overlaid
    - Overlaid + Name
    - + Marker (colors)
    - + Title(s)

  - Advanced
    - Stacked (with example of what type of data this is useful for)
    - manual binning (XBins)
    - Count types (percent, count, density)

  - Gallery
    - ...


- 2D Histograms
  - Simple
    - Basic
    - 2dHistogramContour
    - Colorscale

  - Advanced
    - Binning
    - Custom colorscales

  - Colorbar
    - Positioning
    - Titles
    - Size
    - Colorbar Ticks

  - Gallery
    - https://plot.ly/~chriddyp/631 but without lines

- Axes
  - Advanced
    - Custom ticks: http://nbviewer.ipython.org/github/etpinard/plotly-misc-nbs/blob/master/plotly-tickmode-array.ipynb
- Statistical
  - Quantile plot
  - Control charts
  - Kernel density (1d)
  - Kernel density (2d)

- Interactivity
  - Different types of hovermode: `'x+name+text'`
  - Toggling legend traces

- Vector fields and quiver plots
  - (Chelsea is experimenting with adding these to plotly.tools)

- Functions and SymPy

- Style Guide
  - When to use line shapes> 