[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001604-blue)](https://doi.org/10.82901/nemar.nm001604)

# A multimodal EEG–EMG–IMU dataset of lower-limb locomotion in stroke patients and healthy adults

This raw dataset contains synchronized continuous EEG, EMG, and IMU signals from 70 participants performing lower-limb locomotion tasks. It preserves all 70 BDF recordings from source archive version 1.0.3, deposited as Figshare version 1: https://doi.org/10.6084/m9.figshare.32002830.v1.

Creators: Peipei Gu, Ziwen Guo, Ruibo Wang, Bo Han, Meng Zhang, Zihao Xu, Meiyan Xu, Haijie Liu.
License: Creative Commons Attribution 4.0 International (CC-BY-4.0); see LICENSE.txt. DataCite and the source archive agree on this license.

Scope: all 70 recordings, their channel metadata, their event tables and the inherited channel/event definitions are included. There are 40 stroke participants and 30 healthy adults, with one upstream participant label, one session (01), and one locomotion recording per person. The upstream analysis code, demographic and clinical tables, and scans tables are omitted. The participant table contains labels only. Acquisition dates and patient/recording free text in the BDF headers have been replaced with anonymized values. Signal data records have not been modified.

Each recording has 139 signal channels: 59 EEG, 8 EMG, and 72 IMU channels represented as MISC. The acquisition and deposited sampling frequency is 1000 Hz. BDF header durations sum to 12.448611111 hours. Channel ordering, counts, and sampling frequencies were checked against each BDF header and sidecar. The source reports CPz as the EEG reference and AFz as ground. EMG uses microvolts; acceleration uses g, angular velocity deg/s, and magnetic field G (gauss). These units and the source physical-dimension tokens are documented in the inherited channel definitions and tables. The orientations and positive directions of device axes relative to anatomical coordinates are unavailable and must not be inferred.

Labels: the upstream task label locomotion includes level walking, obstacle crossing, step ascent, and step descent. Existing source event codes and descriptions are preserved in the event tables and task-locomotion_events.json. Walking, obstacle-crossing, and step-ascent onsets were reviewed offline in both cohorts. Step-descent and turn-related annotations were not reviewed offline. Reviewed onset events and corresponding end markers remain separate point events; no new timing or meaning has been inferred.

The source labels these as raw recordings and states that its BIDS export applied no filtering, resampling, or sample-value transformation. Its subsequent analysis pipeline is not part of this deposit. The original prefilter text is not sufficient to establish acquisition cutoffs; source cutoff metadata remain n/a.

Ethics approval, quoted verbatim from the README inside the pinned archive: “The study was approved by the Ethics Committee of Xuanwu Hospital, Capital Medical University.” The source additionally states that written informed consent for participation and publication of de-identified data was obtained before collection. The exact committee approval sentence is recorded in EthicsApprovals.
