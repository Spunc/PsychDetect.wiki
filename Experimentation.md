# Go/no go procedure

Psychdetect allows you to conduct [psychoacoustic](https://en.wikipedia.org/wiki/Psychoacoustics) detection experiments. It employs the go/no go behavioural paradigm, which works as follows:

1. The subject signals that he is ready to start a trial.

2. After a random waiting interval, a stimulus that has to be detected will be emitted.

3. If the subject perceives the stimulus, he reacts upon it and the trial will be recorded as a **hit**. If he does not, the trial will be recorded as a **miss** and a new trial will again follow after a random waiting interval.

4. A hit will be rewarded. Typically, there is no feedback for misses. A response during the waiting interval, that means that there was no stimulus, is an error. How errors are handled, differs:
  * Sometimes, all errors are regarded as **false alarms**.
  * Sometimes, only responses during predefined waiting times or during predefined subintervals of (certain) waiting periods are considered as **false alarms**.

  Feedback after errors differs, too:
  * Sometimes, all errors are ignored.
  * Sometimes, all errors are punished.
  * Sometimes, some errors are punished (e. g. only those that are considered as false alarms).

5. After each subject's response, he needs again to signal his readiness to start the next trial.

See a flowchart of the procedure (with errors excluded) below:

![Flowchart of go/no go procedure](images/trial_flowchart.gif)


Another flowchart shows what happens, if the subject responds before a stimulus has been emitted:

![Flowchart of an errorneous respons](images/error_flowchart.gif)

