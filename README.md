[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001056-blue)](https://doi.org/10.82901/nemar.nm001056)

Overview
--------
Cockx, H.M. (Helena), Oostenveld, R. (Robert), Bloem, B.R. (Bastiaan), Cameron, I.G.M. (Ian), Wezel, R.J.A. van (Richard) (2023)
Cortical activity measured with fNIRS related to freezing of gait in Parkinsons disease. (https://doi.org/10.34973/k7ce-6n58) [Data set].

Please cite both dataset and paper when using this dataset. The final paper was not yet published at the time of publication of this dataset. Please, refer to the final publication of the paper when citing this dataset if available. If not, then cite this preprint:

Cockx, H.M. (Helena), Oostenveld, R. (Robert), Bloem, B.R. (Bastiaan), Cameron, I.G.M. (Ian), Wezel, R.J.A. van (Richard) (2023)
Freezing of gait in Parkinson’s disease is related to imbalanced stopping-related cortical activity. OSF Preprints. (https://doi.org/10.31219/osf.io/uvazs) [preprint].

Experiment description
----------------------
This dataset includes the raw data of 22 participants with Parkinson's disease and self-reported daily freezing, and 22 control participants performing a gait task including 180 degree turns, passing through a narrow doorway, stopping and starting. One participant with Parkinson's did not give permission to share research data and is excluded from this dataset.

Participants walked up and down a corridor, halfway passing through a narrow doorway frame (60 cm wide), and at the ends making 180 degree turns in a square taped on the floor (50 cm wide). The distance between the doorway and the square was set at an individualized walking distance of approximately 20 s. Each 2.5 corridor length, participants were instructed to stop in front of the door or in the square, to make one step through the door or turn around after 15 s, and then to resume walking after another 15 s. The direction of the turns was alternated between each side of the corridor and this direction was switched after each instructed stop. (see task_description.pdf)
All participants completed approximately 4 runs of 6.5 min each. However, runs could be terminated preliminary in case of technical issues or when encountering other problems (e.g., near-falls). In between runs, participants could rest as long as needed. Each run started with 60 s standing upright.
Note that runs not containing any data (e.g., because of technical issues) were removed from the dataset. Some run numbers are therefor not sequential.

fNIRS data was sampled with a multichannel fNIRS device (Artinis Medical Systems, 48 long and 16 short separation channels) bilaterally over the primary motor cortex, the premotor cortex, the supplementary motor cortex, the prefrontal cortex, and the posterior parietal cortex (see optode_layout.pdf).
The 3D positions of the optodes and anatomical landmarks were extracted from 3D scans of the participants head (made with a Structure Sensor, Occipital). Positions were extracted by manually selecting the optodes and anatomical landmarks in the 3D Viewer of MATLAB with the help of the FieldTrip toolbox (Homölle and Oostenveld, 2019).

Motion data was collected with a full-body motion capture system (Xsens) consisting of 17 IMUs. The data of this dataset consists of the (.mvnx) exported data from the MVN Awinda software (version 2020.0.1) and includes acceleration, angular velocity and magnetometer data of each sensor ('sensor'), as well as positions, orientations, or other time derivatives of all body parts ('segments'). Additionally, center of mass position ('COM'), joint angles ('joint'), and foot contact data ('footcontact') are shared. Note that all data (including the sensor data but excluding the joint angles) are presented in a global reference frame with one global coordinate system.

The fNIRS and motion data was minimally processed (fNIRS data resampled from 50 to 60 Hz) and synchronized, so all runs start on time point 0.

Events were either extracted from the motion data, annotated based on videos, or extracted from the stimulus presentation file generated during the experiment (see events.json).

## Dataset type: derivative
- dataset_description.json says DatasetType "derivative" because the release holds optical density, not measured light intensities. The values are those of the release, unchanged.
- The source describes the files as raw data (release README: "This dataset includes the raw data of 22 participants with Parkinson's disease and self-reported daily freezing, and 22 control participants"); the SNIRF files of the release hold optical density (BIDS channel type NIRSCWOPTICALDENSITY), not light intensities. How the optical density was computed from the measured intensities is not described by the source.
