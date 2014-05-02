On loading a wave file, the interface will probably look something like this:

![The chirp GUI showing the spectrogram of a superb starling flight call](http://melizalab.github.io/chirp/doc/chirp_nomask.png)

Immediately beneath the spectrogram are controls that manipulate the appearance of the spectrogram.

- **spectrogram type:** can be 'tfr' or 'hanning'. TFR spectrograms provide much sharper images but take longer to calculate. The pitch-tracking algorithm uses TFR spectrograms under the hood.

- **window size:** controls the time-frequency resolution of the spectrogram. Longer windows give better frequency resolution at the expense of lower temporal resolution.

- **shift:** controls the amount that the analysis window is shifted between frames. Smaller numbers give more finely-spaced frames, which may help in visualizing time-varying signals.

- **color range:** set the dynamic range of the spectrogram, relative to the maximum power of the signal. Smaller values restrict the display to more intense spectrotemporal regions.

- **colormap:** select how power is mapped to color. Different people prefer different colors.

Initially *chirp* will display the entire duration of the signal. Longer signals take longer to analyze, and opening a file more than a few seconds in length can take quite a while. To speed things up, use the 'hanning' spectrogram type, and increase the shift parameter. Future versions of *chirp* will dynamically adjust the shift value depending on the duration of the signal, but for now it's recommended that you split recordings longer than a minute or so into units like motifs or notes before trying to calculate high-resolution spectrograms.

To zoom in on a segment of the signal, select a temporal interval by clicking on the spectrogram with the middle mouse button and drag. Vertical bars will indicate the selected region. Pressing the down arrow key will zoom in on the selected segment. Pressing up will zoom back to the previous viewpoint. When zoomed, pressing left and right arrow keys will pan the viewport across the spectrogram.

To view a restricted range of frequencies, click on the spectrogram with the right mouse button and drag to select the range of interest. The view will zoom in to those frequencies. To zoom back out, press Shift and the up arrow key, or double-click the right mouse button.

To play the recording, press the 'p' button. If a temporal segment is selected, only that segment of the signal will be played. This functionality requires *pyaudio*.

### Selecting temporal and spectrotemporal segments

Segments identify regions of interest in the signal. They can be temporal or spectrotemporal.

Temporal elements are defined by their stop and starting times, and include all the frequencies present in the original recording. Acoustic objects that can be segmented this way include words, syllables, songs, and calls. Because all frequencies are included, a temporal segment will also include any background noise present during the recording.

To create a temporal segment, click on the spectrogram with the middle mouse button and drag to the other endpoint. Press 's' to save the segment.

Spectrotemporal elements are defined by a region in time-frequency space. The shape of this region can be an arbitrarily complex polygon. It can be narrow to include only a few frequencies, and then broaden to include many frequencies at a later point in the signal. If two signals are produced simultaneously, but are spectrotemporally disjoint (i.e. do not have power at the same frequencies at the same times), they can be uniquely specified using a spectrotemporal mask. By carefully defining these masks it's possible to eliminate or reduce interference from background noise. It may also be possible to separate the signals produced by different sources, such as the two sides of a bird's syrinx.

To create a spectrotemporal segment, click on the spectrogram with the left mouse button, then move the mouse to create an outline around the region of interest. Click the left mouse button to close the polygon. Press 's' to save the segment.

### Manipulating segments

When a segment is saved with the 's' key, an entry will appear in the listbox below the spectrogram, and the area associated with the segment will be overlaid on the spectrogram. The visibility of each segment can be controlled by clicking the associated check box, or by using the "Show All" and "Hide All" buttons. Segments selected in the listbox will appear with a thicker outline.

To delete one or more segments, select them in the list by clicking (shift-click to select multiple segments), then click the Delete button.

To merge two or more segments, select them in the list and click Merge. Only spectrotemporal segments can be merged, and if segments don't overlap it's not possible to merge them.

Complex segments can be created by trimming and/or splitting other segments. Under the hood, the segments are defined by polygons that can be simple or complex (i.e. with interior rings), and the **shapely** library is used to perform geometrical operations on those polygons. To remove a region from a segment, draw another region with the left mouse button and press the 'x' key. The drawn region will be subtracted from all the currently defined spectrotemporal segments. Conversely, if you press 'a' after drawing a region, it will be added to all the currently defined segments. Segments can also be directly subtracted from each other. Select two or more segments and press the Subtract button. The smaller segments will all be extracted from the largest one. Finally, you can select two segments and use the Split button to divide the two polygons into mutually disjoint regions.

One of the primary purposes for the spectrotemporal segments is to mask out noise for the pitch tracking algorithm. See [[Calculating pitch]] for further notes on making good masks.

### File operations

Elements can be stored to disk for later editing and for use in further analysis. Both interval and spectrotemporal elements are stored in an *enhanced label* (*ebl*) file. The format of this file is based on the GIS "Well Known Text" standard. Select "Save Elements" from the File menu, or type Ctrl-S (Command-S on Mac). The current display parameters can also be saved from the File menu ("Save Parameters"). Note that the comments in the configuration file are lost in this process, so you may prefer to edit the file by hand.

To facilitate analyzing large libraries of recordings, shortcuts are provided for iterating through the files in a directory. Use Ctrl-N and Ctrl-B to open the next or previous file in the current directory. Make sure to save the *ebl* file before moving to another file.

You can save the current configuration in a file. If a file called 'chirp.cfg' is in the current directory when the program starts, *chirp* will load configuration data from this file. An example config file is provided in the root of the source directory (see [[Configuration file]]).

On startup, if a file with a corresponding name and the *ebl* extension exists, any regions saved in this file will also be loaded.

Next: [[Calculating pitch]]