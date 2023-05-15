# Plot init.
The style parameters are set and the three plots are initialized.

# Data import
The path to the preprocessed data files is defined with 'os.path.realpath()'. The files are then counted ('num_files'). The file names are recorded into 'data_file_names', converted into integers, and added to the 'time' variable, which will be later used to create the time plots.

The data from the data files is then imported and appended to the 'data' array, skipping the header row. 

## Data analysis

### Plotting the data in Kratky plots
The intensity data in the data array is first recalculated for plotting, meaning it is multiplied by *q²*. When this is plotted, we get the Kratky plot.

The data is then plotted into 'fig1' and 'fig2', identically.

### Limits for the fitting interval
An interval is first defined for fitting the curves, according to visual inspection of the peak positions on the graphs ('fit_limit_low' and 'fit_limit_high').

### Initialize of array for the peaks
The array for peaks is initialized.

### Curve fitting, peak finding and plotting the models
The curves get fitted in a 'for' loop. First, 'signal.savgol_filter()' is used to smooth the curve and retrieve the peak. The smoothed curve and peak are plotted onto 'fig2'. Then, the peak index is appended to 'peaks', which is converted to integer type for indexing purposes.

### Time plots
## Bragg distance vs. time
To plot the Bragg distances, the peak positions first have to be converted to Bragg distances according to the Bragg formula, and plotted as a scatter plot. A polynomial regression curve is generated and plotted over the points.

### Transmittance vs. time
Similarly, the transmitance is read from the file and plotted against time.

## Graphs
The plot settings are defined (labels, titles, ...) and the plots saved as image files.