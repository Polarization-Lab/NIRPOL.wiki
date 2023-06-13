## Program Overview
### Program Layout

To run the software, begin by opening _IR Polarimeter Software for NIRPol-X.X.vi_ in LabVEIW 2017 or newer. From here you will be greeted with the software's UI. To run the program, click the arrow in the top left of the page. The left-hand side of the page displays a live view of the cameras output, and below this is the reference detectors waveform chart. To the side of these two you will see the control tabs, as well as useful charts displaying calibration data just below that.

![Home Page of Software](https://github.com/Polarization-Lab/NIRPOL/blob/main/wiki/Instrument%20Control/Home.PNG)
With the program running, you are now able to use the rest of the software's functionality! 

Note: The program must be restarted to change ROI and COM port settings. COM port information can be changed in the top left of the programs block diagram.
### Calibration Tab

In this tab, you will find all of the utility needed to load and save a calibration file. To load a previously saved calibration file, simply type the file path into the **Load Calibration Data** section. To save a file, type it's desired path into the **Save Calibration File** section, and hit **Calibrate**.

![Calibration Tab](https://github.com/Polarization-Lab/NIRPOL/blob/main/wiki/Instrument%20Control/CalibrationTab.PNG)
### Measurement Tab

The measurement tab is where most of this program's user functionality can be found. To enable a feature, simply add a checkmark next to the input. When taking a measurement, add the save file path to **Save Muller Matric Output To (folder)**, select the number of images to average, and hit the button labeled **Start Measurement**. 

![Measurement Tab](https://github.com/Polarization-Lab/NIRPOL/blob/main/wiki/Instrument%20Control/MeasurementTab.PNG)
### Manual Controls

The manual controls tab comes in handy before a measurement is taken. In this tab it is important that the camera exposure and laser power are both set to a desired level. Beyond this, the laser can be toggled on and off, and the retarder motors can be spun. This can be useful when troubleshooting. 

![Manual Controls](https://github.com/Polarization-Lab/NIRPOL/blob/main/wiki/Instrument%20Control/ManualControlsTab.PNG)