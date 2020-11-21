The main goal in this step is to get the marked-up records, which allow us to evaluate the accuracy of detection S1 and S2 tones.

Content:
1. [Data source](#Data-source)
2. [Records preparing](#Records-preparing)
3. [Mark up the records](#Mark-up-the-records)

# Data source

## [Classifying Heart Sounds Challenge]

Data has been gathered from two sources: (A) from the general public via the iStethoscope Pro iPhone app, provided in Dataset A, and (B) from a clinical trial in hospitals using the digital stethoscope DigiScope, provided in Dataset B. They are divided into three categories: 
* In the **Normal category** there are normal, healthy heart sounds. These may contain noise in the final second of the recording as the device is removed from the body. They may contain a variety of background noises (from traffic to radios). They may also contain occasional random noise corresponding to breathing, or brushing the microphone against clothing or skin. A normal heart sound has a clear “lub dub, lub dub” pattern, with the time from “lub” to “dub” shorter than the time from “dub” to the next “lub” (when the heart rate is less than 140 beats per minute).
* **Heart murmurs** sound as though there is a “whooshing, roaring, rumbling, or turbulent fluid” noise in one of two temporal locations: (1) between “lub” and “dub”, or (2) between “dub” and “lub”. They can be a symptom of many heart disorders, some serious. There will still be a “lub” and a “dub”. One of the things that confuses non-medically trained people is that murmurs happen between lub and dub or between dub and lub; not on lub and not on dub.
* **Extra heart sounds** can be identified because there is an additional sound, e.g. a “lub-lub dub” or a “lub dub-dub”. An extra heart sound may not be a sign of disease.  However, in some situations it is an important sign of disease, which if detected early could help a person.  The extra heart sound is important to be able to detect as it cannot be detected by ultrasound very well.

## [PhysioNet]

It contains records collected from a variety of clinical or nonclinical (such as in-home visits) environments. The training set consists of five databases (A through E) containing a total of 3,126 heart sound recordings, lasting from 5 seconds to just over 120 seconds. The heart sound recordings were divided into two types: normal and abnormal heart sound recordings. The normal recordings were from healthy subjects and the abnormal ones were from patients with a confirmed cardiac diagnosis. The patients suffer from a variety of illnesses (which we do not provide on a case-by-case basis), but typically they are heart valve defects and coronary artery disease patients. Heart valve defects include mitral valve prolapse, mitral regurgitation, aortic stenosis and valvular surgery. All the recordings from the patients were generally labeled as abnormal.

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

The archive with marked-up records [can be found here].

[PhysioNet]: https://physionet.org/content/challenge-2016/1.0.0/#files
[the callback]: https://github.com/LexLunnyi/heart_wav_processing/blob/S1_S2_parameters/mats/plotPCGCallback.m
[Classifying Heart Sounds Challenge]: http://www.peterjbentley.com/heartchallenge/
[can be found here]: https://drive.google.com/drive/folders/1UP8Twftj87HFn5_DiLef9QrS1FSqBDSb?usp=sharing