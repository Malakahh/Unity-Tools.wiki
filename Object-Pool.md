The purpose of an object pool is essentially enabling recycling of objects, and it is done for performance reasons, see https://en.wikipedia.org/wiki/Object_pool_pattern.

# Methods

Name | Parameters | Description
--- | --- | ---
`T Acquire<T>() where T : new()` | **T:** Type of object to acquire. | Acquires an object from the object pool.
`void Release<T>(T obj)` | **T:** Object type to release. **obj:** Object to release. | Releases an object back into the pool.
`void SetLowerInstantiationThreshold<T>(int threshold)` | **T:** Object type to set threshold for. **threshold:** The new lower threshold. | Sets the lower threshold for when instantiation of new objects should begin. Defaults to 1. If things are spawned often, i.e. bullets, you want to set this higher.
`int GetLowerInstatiationThreshold<T>()` | **T:** Object type to get threshold for. | Gets the lower threshold for when instatiation of new objects should begin. Defaults to 1. Returns -1 on fail.
`int GetInstanceCountTotal<T>()` | **T:** Object type. | Gets the total instance count of objects of a given type that exists, both in and out of the pool.

# Example

![](https://github.com/Malakahh/Unity-Tools/blob/master/TutorialImages/objectpoolFiles.PNG) | ![](https://github.com/Malakahh/Unity-Tools/blob/master/TutorialImages/objectpoolInspector.PNG)
--- | ---
**Figure A** | **Figure B**