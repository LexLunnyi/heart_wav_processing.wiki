The main goal in this step is to get the marked-up records, which allow us to evaluate the accuracy of detection S1 and S2 tones.

Content:
1. [Data source](#Data-source)
2. [Records preparing](#Records-preparing)
3. [Mark up the records](#Mark-up-the-records)

# Data source

http://www.peterjbentley.com/heartchallenge/

As the data source, we will use a database of heart records, which are got from [PhysioNet]. It contains records collected from a variety of clinical or nonclinical (such as in-home visits) environments. The training set consists of five databases (A through E) containing a total of 3,126 heart sound recordings, lasting from 5 seconds to just over 120 seconds. The heart sound recordings were divided into two types: normal and abnormal heart sound recordings. The normal recordings were from healthy subjects and the abnormal ones were from patients with a confirmed cardiac diagnosis. The patients suffer from a variety of illnesses (which we do not provide on a case-by-case basis), but typically they are heart valve defects and coronary artery disease patients. Heart valve defects include mitral valve prolapse, mitral regurgitation, aortic stenosis and valvular surgery. All the recordings from the patients were generally labeled as abnormal.

# Records preparing

Our main goal in this step is to prepare records for the markup process. As the mentioned process will be done by using MatLab we have to export records from WAV-files to files with the ".mat" extension (the binary data container format that the MATLAB program uses).
Because for output format was chosen CSV (simple and very common) and all further processing will store results to files in this format, implement next steps:
* reading WAV-files, extract plain sample values;
* store these values to CSV-files with the according to names;
* load it using MatLab, convert to files with the ".mat" extension.

# Mark up the records

Now we have records, fitted to MatLab processing. Develop small pieces of code, which allow making markup:
* plot the graph;
* add a callback for key pressing;
* in [the callback] wait for two mouse click (one for begin of Sx tone and one for its end);
* mark up the samples between two points as belonging to Sx tone.

As a result, for all records we will have a table with two columns: SIGNAL and MANUAL (where the second one has value 1 if the sample belongs to Sx tone else it has value 0). And it looks like:

![Example](https://user-images.githubusercontent.com/13947239/73942800-bb55a000-4900-11ea-932f-6907618ab63c.png)

[PhysioNet]: https://physionet.org/content/challenge-2016/1.0.0/#files
[the callback]: https://github.com/LexLunnyi/heart_wav_processing/blob/S1_S2_parameters/mats/plotPCGCallback.m