App.js ties the application together by merging the presets, the model and the features.

# App class 

Create the three.js canvas, which contains the tilings.

## Attributes
* Number **WIDTH**
* Number **HEIGHT**
* Number **ratio**
* THREE.js required attributes : **scene**, **camera**, **renderer**, **controls**

## Methods

### void reset_size()
Automatic rescaling of the canvas


# Application state variables 


* Tiling **currentGrid**
> This variable contains the current Tiling if generated.
* Array<THREE.Color> **cmap**
* Boolean **play**
* App **app**
* Number **SPEED**
* Number **delay**
* Number **selectedTile**
* Array<Tiling> **savedConfigs**

## Methods

