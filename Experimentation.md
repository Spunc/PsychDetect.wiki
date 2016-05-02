# Go/no go procedure

PsychDetect allows you to conduct [psychoacoustic](https://en.wikipedia.org/wiki/Psychoacoustics) detection experiments. It employs the go/no go behavioural paradigm, which works as follows:

1. The subject signals that he is ready to start a trial.

2. After a random waiting interval, a stimulus that has to be detected will be emitted.

3. If the subject perceives the stimulus, he reacts upon it and the trial will be recorded as a **hit**. If he does not, the trial will be recorded as a **miss** and a new trial will again follow after a random waiting interval.

4. A hit will be rewarded. Typically, there is no feedback for misses. A response during the waiting interval, that means that there was no stimulus, is an error. How errors are handled, differs (for an extended explanation, see [below](#analysing-experimental-data)):
  * Sometimes, all errors are regarded as **false alarms**.
  * Sometimes, only responses during predefined waiting times or during predefined subintervals of (certain) waiting periods are considered as **false alarms**.

  Feedback after errors differs, too:
  * Sometimes, all errors are ignored.
  * Sometimes, all errors are punished.
  * Sometimes, some errors are punished (e. g. only those that are considered as false alarms).

5. After each subject's response, he needs again to signal his readiness to start the next trial.

See a flowchart of the procedure (with errors excluded) below:

![Flowchart of go/no go procedure](images/trial_flowchart.gif)


Another flowchart shows what happens, if the subject responds before a stimulus has been emitted, which is an error:

![Flowchart of an errorneous respons](images/error_flowchart.gif)

# Analysing experimental data

Go/no go are commonly analysed by means of the [Signal Detection Theory](https://en.wikipedia.org/wiki/Detection_theory).

To make use of it, we need to measure four categories: **hits**, **misses**, **correct rejections** and **false alarms**. While the former two categories are easily identified in a go/no go experiment, the latter have to be defined. One possibility is to treat a go/no go experiment as if it was a *two alternatives forced choice* (2AFC) task. As the name suggests, during a 2AFC experiment, a subjects is prompted to respond with one of two choices. In the case of a signal detection task, these will be "signal is present" and "signal is not present".

The trick is then to have sham or catch trials with no stimuli present next to the real trials, and to only look for responses within a predefined time window (maximum reaction time) directly after stimulus or non-stimulus presentation. The mapping between experimental events and detection theory categories is then as follows:

| Trial category | Response | Detection theory category |
| -------------- | -------- | ------------------------- |
| trial          | yes      | hit                       |
| trial          | no       | miss                      |
| catch trial    | yes      | false alarm               |
| catch trial    | no       | correct rejection         |

