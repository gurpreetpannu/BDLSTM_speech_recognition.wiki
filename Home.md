I used the wiki page to better explain the model I developed and some of the steps which would need further explaining.

## MFCC features
The choice between using MEL spectrogram and MFCC features was not an easy one. While the former gives a simpler representation of the audio data the latter is better at representing the audio after removing background noise and other unnecessary information.
I then went ahead and created the DL model and testing it on both representations of audio file and the clear winner was MFCC in this case. Hence I will just breifly describe what MFCC is.
> Mel Frequency Cepstral Coefficents (MFCCs) are a feature widely used in automatic speech and speaker recognition. They were introduced by Davis and Mermelstein in the 1980's, and have been state-of-the-art ever since. Prior to the introduction of MFCCs, Linear Prediction Coefficients (LPCs) and Linear Prediction Cepstral Coefficients (LPCCs) (click here for a tutorial on cepstrum and LPCCs) and were the main feature type for automatic speech recognition (ASR), especially with HMM classifiers.

For a better understanding of MFCC please read [here.](https://medium.com/@jonathan_hui/speech-recognition-feature-extraction-mfcc-plp-5455f5a69dd9)

## Preprocessing
Once the mfcc were extracted (at the default sampling rate of 22500 Hz), it needed to be preprocessed before feeding in the model. The following steps were done in order:
1. Encoding the y-labels (35 classes) to a one hot encoded vector.
2. Using `RandomOverSampler` function from `imblearn` to rebalance the data so that the minority to majority ratio is 1. However a better choice of function would be SMOTE but the computational time added by it was a major hindrance to using it.
3. Lastly I reshaped it to a 4D array before feeding in the model.

## Model Building
The model i decided to use was a 3 layer Conv2D model followed by 2 layers of Bidirectional LSTM and finally a time-distributed dense layer and some final dense layers. I used a `Normalization2D` layer from `kapre` library which is a really helpful audio processing [library.](https://github.com/keunwoochoi/kapre) 
The training of the model was initialised using the `adam` optimizer and `categorical_crossentropy` loss function. The training I added two keras callbacks of `EarlyStopping` and `ReduceLRonPlateau` which are novel ways to hypertune the parameters and optimise model training.

Finally I was able to achieve 93% accuracy on test set over 35 classes. The model has a size of less than 15 Mb and can be trained in less than 30 min on the basis of which I can certainly say it is a scalable model. 