Data Acquisition and plotting for this activity is accomplished using a graphical user interface (GUI) developed in Python. Source code for this package is found in the main repository under ["PythonPlotting"](https://github.com/DCHartlen/WindEnergyActivity/tree/master/PythonPlotting). The entry point to this set of files is "AcquisitionScript.py". A single-file executable of these scripts, which run without needing to install Python and the required packages is available for download in the [releases section](https://github.com/DCHartlen/WindEnergyActivity/releases) of this repository.

![GUI Screenshot](https://github.com/DCHartlen/WindEnergyActivity/blob/master/ImagesforReadmeWiki/GUIScreenshot.PNG)

## Operation

Operation of the acquisition package is simple. Plug in the microcontroller and run the acquisition package executable to start the GUI. The microcontroller should be plugged in before running the GUI. The package attempts to set all required parameters for the user, so no setup should be necessary. However, contingencies are detailed below.

To start plotting, hit the start button. In addition to plotting the voltage read by the microcontroller, this package also tracks the maximum voltage which was reached by the turbine. All data is filtered using a first-order, low-pass filter. The filter parameter used to adjust the smoothness of the voltage being plotted can be changed by selecting "Set Filter Parameters" under "Options" in the menu bar at the top of the GUI. To stop collecting voltage, hit the stop button. This does not reset the plotted data or maximum voltage reached. To reset the plot and prepare for another test, hit the restart button.

There is a status bar at the bottom of the GUI. This bar prints messages that echo the actions taken by the user and provide error messages if something goes wrong. 

The package automatically tries to determine which COM port on the computer is being used by the microcontroller for communication. This system is pretty effective in most situations. However, if when you hit start and the plotting does commence and an error message is thrown to the status bar, selection of the wrong COM port is the most likely issue. To select an alternative COM Port, please go to "Select COM Port" under "Options" in the top menu bar. The dialog box lists all available COM ports in use on your computer. Simply choose an alternative one and hit OK. Do not attempt to change COM port while collecting data.

## Modification

If you are interested in modifying and running this source code without the executable, feel free. The source code was developed with Python 3.6 and compiled into a single file executable using PyInstaller. Third Party packages used in this source code are listed below.

* PyQt 5: Powers the GUI
* PyQtGraph: Used for plotting
* Numpy: Used for numerical manipulation
* pySerial: Used to read the data coming from the microcontroller

