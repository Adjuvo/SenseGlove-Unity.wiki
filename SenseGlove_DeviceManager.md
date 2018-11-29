*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Util](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Utility-Scripts)*

*Namespace : UnityEngine / Parent Class : MonoBehaviour*

## Description
The SenseGlove_DeviceManager is responsible for detecting new Sense Glove Connections, and disposing of them once the application exits. These connections are then linked to SenseGlove_Objects within the scene, based on their connection parameters.

## Properties
|Type|Name|Description|
|---|---|---|
|List<[SenseGlove_Object](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Object)>|senseGloves|Sense Glove connections will be assigned to these SenseGlove_Objects, in this order, though dependent on their connection parameters.|

## Methods
|Type|Name|Description|
|---|---|---|
|-|AddToWatchList(SenseGlove_Object)|Add a SenseGlove_Object to this Device Manager's watch list, which automatically connects a new Sense Glove if one is detected.|
|(s) SenseGlove|GetSenseGlove(int)|Retrieve an internal Sense Glove object to connect to a SenseGlove_Object.|
|(s) -|LinkObject(SenseGlove_Object, int)|Link the desired SenseGlove_Object to a sense glove in DeviceManager Memory.|

## Events
|Type|Name|Description|
|---|---|---|
|(e)|[GloveDetected](https://github.com/Adjuvo/SenseGlove-Unity/wiki/GloveDetectedArgs)|Fires when a new Sense Glove connects to the system.|


# Intended Use

The SenseGlove_DeviceManager supports two use cases: 1) Connecting specific SenseGlove_Objects within the Scene, and 2) Instantiating the right (SenseGlove) prefabs.

## 1 - Connecting to specific Objects



## 2 - Instantiating Prefabs

