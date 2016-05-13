There are two basic possibilities to change the behaviour of the experimental procedure:

1. Use different implementations of `AudioPlayer`, `AudioObjectGenerator`, and `InputOutputDevice`.
2. Create subclasses of `ExperimentState` and integrate them into `ExperimentController`.

### Using different implementations for `AudioPlayer`, `AudioObjectGenerator`, and `InputOutputDevice`

The classes `AudioPlayer`, `AudioObjectGenerator`, and `InputOutputDevice` are all abstract classes. To provide your own functionality, you have to extend (inherit) these classes, which involves to code implementations for all abstract methods. To get more information about these interfaces, see [[Architecture|Architecture]].

To use your new classes, just initialize an instance of `ExperimentController` with instances of your new classes, as described here: [[ExperimentController|Architecture#experimentcontroller]].