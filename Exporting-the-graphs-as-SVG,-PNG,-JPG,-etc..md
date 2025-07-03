LC-Inspector uses the interactive [pyqtgraph](https://www.pyqtgraph.org/) library to display chromatography and mass spectrometry data, which allows for interactive graph viewing, easy data transformation (sum, average, log, power operations, etc.) and exporting. 

The plot options window can be opened by right-clicking any plot in LC-Inspector.

There are multiple ways of editing and exporting the data:

[1. Copying to system clipboard](https://github.com/MateuszFido/LC-Inspector/wiki/Exporting-the-graphs-as-SVG%2C-PNG%2C-JPG%2C-etc./_edit#copying-to-system-clipboard)  
[2. Exporting as a file](https://github.com/MateuszFido/LC-Inspector/wiki/Exporting-the-graphs-as-SVG%2C-PNG%2C-JPG%2C-etc./_edit#exporting-as-a-file)  
[3. Exporting as a matplotlib window](https://github.com/MateuszFido/LC-Inspector/wiki/Exporting-the-graphs-as-SVG%2C-PNG%2C-JPG%2C-etc./_edit#exporting-as-a-matplotlib-window)  
[4. Exporting the data as CSV](https://github.com/MateuszFido/LC-Inspector/wiki/Exporting-the-graphs-as-SVG%2C-PNG%2C-JPG%2C-etc./_edit#exporting-the-data-as-csv) 
 
## Copying to system clipboard

You can easily copy a graph directly to clipboard using the export interface.

Example:

<p align="center">
<img src="https://github.com/user-attachments/assets/c1ea29af-b202-4ce7-a537-a5ee0f96dc3f" width=800 height=525 />
</p> 

## Exporting as a file 

Similarly, images can be saved as a file, specifying the dimensions and the export path. 

You can export the entire scene, only the plot in question, or only the currently visible area. 

<p align="center">
<img src="https://github.com/user-attachments/assets/1487ef52-03b5-4c58-b3fa-8d775d32f310" width=400 height=525 /> 
</p>

For more information on exporting, check out PyQtGraph's documentation: https://pyqtgraph.readthedocs.io/en/latest/user_guide/exporting.html

## Exporting as a matplotlib window 

PyQtGraph can easily convert its graphs to interactive matplotlib windows. 

Matplotlib is a very well-established and mature graphing library for Python and many users may be more familiar with it. 

<p align="center">
<img src="https://github.com/user-attachments/assets/86d4ec83-104d-47b9-b9c3-8d80165fe769" width=550 height=400 />
</p>

The conversion loses annotations, legends, and titles but maintains flexibility for users who are more familiar with matplotlib's interface. The matplotlib window can then itself be exported into many other file formats, including SVG, PNG, PDF, PGF, and TIFF. 


## Exporting the data as CSV 

Similarly, the underlying raw data of every plot window can be exported into a CSV file. 

Here is an example of exporting the m/z window from one mass spectrometry data scan: 

<p align="center">
<img src="https://github.com/user-attachments/assets/1e0b1afa-6b62-4110-b529-89ca3ed6e16f" width=550 height=500/>
<img src="https://github.com/user-attachments/assets/4f2005f4-aa15-477d-9d7c-fa54118ec9b0" width=500 height=500/>
</p>

If there are many traces on the same plot (e.g., extracted ion chromatograms containing many different ion traces for the same compound), they can all be exported as separate Y axes with a common X axis. This can be set in the columnMode variable of the export window.

This is very handy if you use separate graphing libraries or external software to create your figures. 

#

Dataset used: 

https://massive.ucsd.edu/ProteoSAFe/dataset.jsp?task=0cf7682cf8e747ceb5fa071c1f283ede

Related publication DOI: [10.1021/acs.analchem.2c04859](https://doi.org/10.1021/acs.analchem.2c04859)