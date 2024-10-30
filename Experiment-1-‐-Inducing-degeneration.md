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

# Where to look for generated data

At ```dynamic-neural-field-degeneration\dynamic-neural-field-degeneration\data\results``` you will find ```.txt``` files with the evolution of the output field centroid as degeneration occurs for each position and degenerative condition.

Additionally, you will find a ```analysis-files``` folder with some .R scripts used to generate some plots (```plots``` folder) and some statistical analysis (```analysis``` folder).

<table>
  <tr>
    <td><img src="https://github.com/Jgocunha/dynamic-neural-field-degeneration/blob/inducing-degeneration/dynamic-neural-field-degeneration/data/results/analysis-files/plots/max-abs-dev-N-trials/10/deactivate%20post-synaptic%20neurons.gif" width="200" /></td>
    <td><img src="https://github.com/Jgocunha/dynamic-neural-field-degeneration/blob/inducing-degeneration/dynamic-neural-field-degeneration/data/results/analysis-files/plots/max-abs-dev-N-trials/10/deactivate%20pre-synaptic%20neurons.gif" width="200" /></td>
    <td><img src="https://github.com/Jgocunha/dynamic-neural-field-degeneration/blob/inducing-degeneration/dynamic-neural-field-degeneration/data/results/analysis-files/plots/max-abs-dev-N-trials/10/deactivate%20weights.gif" width="200" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/Jgocunha/dynamic-neural-field-degeneration/blob/inducing-degeneration/dynamic-neural-field-degeneration/data/results/analysis-files/plots/max-abs-dev-N-trials/10/randomize%20weights.gif" width="200" /></td>
    <td><img src="https://github.com/Jgocunha/dynamic-neural-field-degeneration/blob/inducing-degeneration/dynamic-neural-field-degeneration/data/results/analysis-files/plots/max-abs-dev-N-trials/10/reduce%200.005%20weights.gif" width="200" /></td>
    <td><img src="https://github.com/Jgocunha/dynamic-neural-field-degeneration/blob/inducing-degeneration/dynamic-neural-field-degeneration/data/results/analysis-files/plots/max-abs-dev-N-trials/10/reduce%200.005%20weights.gif" width="200" /></td>
  </tr>
</table>
