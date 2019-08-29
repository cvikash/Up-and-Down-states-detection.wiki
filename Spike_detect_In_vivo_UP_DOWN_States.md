## <Spike_detect_In_vivo_UP_DOWN_States>
###  Input arguments: .abf file containing LFP recording on one channel and juxta recording on another

###                           **frequency bands for state detection. Ex. [1 2;2 4]
###                           **minimum period between states
###                           **minimum periods of a state



This script takes *.abf file as an input and then separate the LFP signal and Juxta signal in two different variables. Then it computes basic information from the signal, ex. sampling frequency, number of samples and etc. Then the juxta signal is filtered using a butter-worth high pass filter at the cut off frequency of 0.1 Hz to remove the drift from the signal. After filtering, the signal is being mean corrected. Next, the script filters the LFP signal using a high pass elliptical filter. Then it mean-corrects the LFP signal and decimates to 1 kHz. Next, a function _findpeaks_ from chronux is used to detect the 
spikes only from juxta recording which can be seen in first subplot of first figure. On the next two subplot of first figure, filtered and unfiltered LFP signal get plotted. In the last subplot of the first figure, the script plots spectrogram of LFP signal using a function _mtspecgramc_ in chronux folder. Second figure plots the same spectrogram as the last subplot of first figure. The third figure displays LFP and MUAs. Next, it organizes some data in a structure and saves in the same file path. Next section in the script is all about state detection. In the beginning of this section, important parameters for the detection are defined. Then some parameters like evidence variable, Up and Down threshold etc. are being estimated and then these parameters are being fed to another function to calculate the Up and Down states.

Next the the evidence variable and detected Up and Down are being plotted. Then the distribution of duration of Up states is plotted. After obtaining the states, this script computes the power spectral density in Up state, Down state and whole LFP signal and plots. Next, a figure is generated showing states labeled on both juxta and LFP recording. Then this script quantifies spikes occurring in each Up state and generates a figure showing distribution of spikes occurring in Up state.
In the end, it asks the user whether he/she wants to start the phase locking analysis. 