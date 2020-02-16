I used the wiki page to better explain the model I developed and some of the steps which would need further explaining.

## MFCC features
The choice between using MEL spectrogram and MFCC features was not an easy one. While the former gives a simpler representation of the audio data the latter is better at representing the audio after removing background noise and other unnecessary information.
I then went ahead and created the DL model and testing it on both representations of audio file and the clear winner was MFCC in this case. Hence I will just breifly describe what MFCC is.
> Mel Frequency Cepstral Coefficents (MFCCs) are a feature widely used in automatic speech and speaker recognition. They were introduced by Davis and Mermelstein in the 1980's, and have been state-of-the-art ever since. Prior to the introduction of MFCCs, Linear Prediction Coefficients (LPCs) and Linear Prediction Cepstral Coefficients (LPCCs) (click here for a tutorial on cepstrum and LPCCs) and were the main feature type for automatic speech recognition (ASR), especially with HMM classifiers.

For a better understanding of MFCC please read [here.](https://medium.com/@jonathan_hui/speech-recognition-feature-extraction-mfcc-plp-5455f5a69dd9)