There are two basic possibilities to change the behaviour of the experimental procedure:

1. Use different implementations of `AudioPlayer`, `AudioObjectGenerator`, and `InputOutputDevice`.
2. Create subclasses of `ExperimentState` and integrate them into `ExperimentController`.

## Using different implementations for `AudioPlayer`, `AudioObjectGenerator`, and `InputOutputDevice`

The classes `AudioPlayer`, `AudioObjectGenerator`, and `InputOutputDevice` are all abstract classes. To provide your own functionality, you have to extend (inherit) these classes, which involves to code implementations for all abstract methods. To get more information about these interfaces, see [[Architecture|Architecture]].

To use your new classes, just initialize an instance of `ExperimentController` with instances of your new classes, as described [[here|Architecture#experimentcontroller]].

## Create subclasses of `ExperimentState`

The `ExperimentController` uses the [state pattern](https://en.wikipedia.org/wiki/State_pattern) to organize the experimental procedure. The mapping between experimental states and its representing software classes are currently:

|Experimental state           | Software implementation|
|-----------------------------|------------------------|
|Experiment running/idle mode | ReadyDebounceState     |
|Subject ready for trial      | TrialState             |
|Subject received a reward    | AfterCorrectState      |

All states extend the abstract base class `ExperimentState`, which defines the following abstract methods:
* `init()` - this method is called, when the current state changes to this state.
* `ascend()` - this method is called, when the subject operates the I/O device to signal being ready for the next trial.
* `descend()` - this method is called, when the subject operates the I/O device for a response.

Furthermore, each state has access to the `ExperimentController`, thereby allowing states, amongst others, to move on to another state (by calling `setState(newState)`), to give a reward, or to signal an event.

Do the following steps to extend the states of `ExperimentController`:

1. Create a subclass of `ExperimentState` and implement all abstract methods. (Those methods may be empty.)  
2. In the constructor of `ExperimentController`, create an instance of the new class and assign it to `this.states.<newStateName>`.  
3. In `setState(newState)` of `ExperimentController`, append an additional case for the new state to the switch statement, like:
  ```
  case '<newStateLabel>'

      this.currentState = this.states.<newStateName>;
  ```
4. Put `setState('<newStateLabel>')` at any desired location of other `ExperimentState`s.