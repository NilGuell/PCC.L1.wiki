Welcome to the PCC.L1 wiki!  

**INTRODUCTION**

Epilepsy is a very common neurological disease which can be described as "excessive or synchronous neuronal activity in the brain"[1]. This disease affects 50 million people worldwide and isn't always an available treatment for it. Some of the patients can be treated with anticonvulsive drugs but this type of treatment isn't always successful so the next option is the surgery. This intervention consists of resecting the focal area of the brain that causes the seizures, however, it's not that easy to find. By using the data collected with electroencephalography (EEG) this focal area can be deduced. 

EEG is a diagnosis and measuring technique that consists of the placement of electrodes in the patients scalp that monitor the brains electric activity during a time period. This type of technique is not aggressive but at the same time can show non-conclusive or not useful data, so a more dangerous procedure has to be done. This is the invasive electroencephalography (iEEG), which is similar to the regular EEG, but in this case the electrodes are placed over the brain surface or even inside the brain cortex. The data collected is much more richer but at the same time very patient independent. This is because as it's a very invasive technique not the same number of electrodes can be placed, or the locations can be very different. This is interesting because afterwards this data will have to be processed by the same algorithm for different patients, so that a generalized mechanism is found.

The data used was collected from 6 different patients, 5 of them suffering from temporal lobe epilepsy (TLE) and 1 of them from parietal lobe epilepsy (PLE). They all underwent iEEG and afterwards went through surgery, all of them resulting seizure free after the intervention.

**METHODOLOGY**

In this work 12 different signal analysis techniques are studied, so that all dynamics of the brain activity are studied. This techniques consist of 8 linear, 2 non-linear and 2 surrogate corrected measures. This extensive list allows an intensive analysis of brain dynamics and its behavior. 

<img width="618" alt="Captura de pantalla 2023-05-31 a les 23 08 31" src="https://github.com/NilGuell/PCC.L1/assets/132483243/7ef761b3-ccda-4661-9549-30e824b75e60">

Table 1 in Montano Hernández, María. Evaluating signal analysis results with machine learning algorithms: Application to electroencephalogram of epilepsy patients. 2017

This is a table where the different signal analysis name and type are shown. The linear measures focus on the linear dynamics of the brain. The non-linear ones try to describe the phase plane of the brain, however they can be limited by the stochastic structure of the data, so this is why the two surrogate connected measures are used. This measures try to make the non-linear dynamics answer strictly to non-linear dynamics by a substitution method. Each signal is described in more detail in the work.

Afterwards the clustering algorithm is chosen. Looking and analyzing different previous works done before, the conclusion of the author is that for this work the best algorithm is the _k-means_. 


**RESULTS**

The results of this were a bit out of expectations, as the signal analysis techniques and algorithm performance was not as good as expected.
However useful information was gathered through the discussion of this results. Let's take a look for example at this figure:

<img width="591" alt="Captura de pantalla 2023-05-31 a les 23 25 22" src="https://github.com/NilGuell/PCC.L1/assets/132483243/5b0c51ba-ffb1-4cd2-8e95-df09f68ed94a">

Figure 1 in Montano Hernández, María. Evaluating signal analysis results with machine learning algorithms: Application to electroencephalogram of epilepsy patients. 2017 

This are the results for one of the patients, more specifically the results for the Delta measure, one of the linear analysis techniques. In this case we can see that a clear pattern differenced by the delta activity. The rows marked with * are the ones that were resected after when the patients underwent surgery. As we can see the delta activity was considerably higher in the resected areas during the pre-ictal period. The rest of the results for the different 12 signal analysis techniques are explained in the results section of the work.

However, not all measures showed a good performance, and even some of them showed inverse behaviors between them.


**DISCUSSION**

Even if results didn't actually work out as expected (in terms of having a general consensus with previous works), great conclusions can be extracted. It's important before to try to understand the different results obtained comparing to previous literature. First of all, as it was said before, the heterogeneity of the patients made the task much more difficult as data was very different among patients so the algorithm performance could have been affected. Also in previous literature the data used was usually obtained from patients with a much more homogeneous data, as the suffered from the same type of epilepsy, and the same iEEG was done to them. 

However, after seeing the results obtained, it's really interesting to see this work as a tool for further works as the results obtained are not strictly wrong, they just describe a different system that can perfectly be useful in the future.

For further information about the subject, go to the complete work:

1. Montano Hernández, María. Evaluating signal analysis results with machine learning algorithms: Application to electroencephalogram of epilepsy patients. 2017
