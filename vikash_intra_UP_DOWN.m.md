##  <vikash_intra_UP_DOWN.m>

### Input argument/s:             *.abf file containing whole-cell intracellular recording on one channel and LFP on second channel. 


The purpose of this script is to extract useful bandwidths and theta values specific to the brain region of recording or anesthesia. This scripts starts with the processing of intracellular recording. In First step, this script median filter whole-cell intracellular signal with a user defined median filter window. The second step is to
use a band-pass filter with the bandwidth [0.1 20], 0.1 to remove the drift in the data and 20 Hz as cutoff frequency to pass slow changes in signal which clearly show bi-stable system of high and low signal level. Then it plots the intracellular recording which is the first figure that the script spits out and holds it for some time. After that it plots the histograms of the whole-cell intracellular recording (upper 1 percentile excluded) with user defined bin size. 
In the next step, it tries to fit histograms with Gaussian mixture distribution. After this Gaussian mixture distribution, it calculates mean and standard deviation and by using that it calculates the upper and lower threshold for detecting UP and DOWN states. With this threshold it calculates the periods for UP and DOWN states. Then corrects for the boundaries and discards those which are lesser than a predefined period for a state (UP or DOWN). Then it plots these UP and DOWN states on the figure 1 which was on hold. 

In the second part of the script, it processes LFP based on the information about Up and Down states that we get from first part. It starts with passing the frequency below 200 Hz, to remove the MUA activity. Then it decimates/down-samples the LFP to 1 KHz. Next, it generates a plot where Up and Down states that we get from first part of this script are plotted on pre-processed LFP signal. Then to check whether Up and Down states differ in power spectrum content or not, it estimates power spectrum of LFP signal labeled Up state and Down state, separately. A figure is generated showing power spectrum of Up state labeled LFP signal, Down state labeled LFP signal and whole LFP signal. Next, to quantify the difference in power spectrum of Up and Down state parts of LFP signal, it calculates the ratio, UP/DOWN.


