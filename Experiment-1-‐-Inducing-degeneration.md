# What does this experiment consist of?

# How to run?

## Building

1. ```git checkout inducing-degeneration```.
2. Open ```dynamic-neural-field-degeneration``` folder and run ```build.bat```.
3. The ```inducing-degeneration.exe``` will be located in ```dynamic-neural-field-degeneration\dynamic-neural-field-degeneration\build\x64-release\Release\```.

## Setting up the experiment

You will only need to build the project once, afterwards if you want to change the experiment parameters, you just have to change the ```experiment_parameters.json``` file. In this file, you will have the following options (hopefully, the names of the variables are pretty self-explanatory):

```json
{
  "experiment_parameters": {
    "numberOfTrials": 100,
    "startingExternalStimulus": 0,
    "decisionTolerance": 2.0,
    "isDataSavingOn": false,
    "isVisualizationOn": true,
    "isDebugModeOn": true
  },

  "degeneration_parameters": {
    "#comment_type": "NEURONS_DEACTIVATE, WEIGHTS_RANDOMIZE, WEIGHTS_REDUCE, WEIGHTS_DEACTIVATE",
    "experimentType": "NEURONS_DEACTIVATE",
    "#comment_total_number": "720*280 = 201600 or 720 or 280",
    "totalNumberOfElementsToDegenerate": 720,
    "#comment_fieldToDegenerate": "perceptual, output",
    "fieldToDegenerate": "perceptual",
    "numberOfElementsToDegeneratePerIteration": 1,
    "initialPercentageOfDegeneration": 0,
    "targetPercentageOfDegeneration": 100,
    "incrementOfDegenerationInPercentage": 1
  }
}
```
