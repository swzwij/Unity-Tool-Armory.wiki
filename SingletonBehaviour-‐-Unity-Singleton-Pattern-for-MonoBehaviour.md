# SingletonBehaviour - Unity Singleton Pattern for MonoBehaviour

## Overview

`SingletonBehaviour` is a generic Unity Singleton pattern implementation designed for MonoBehaviour-derived classes. This pattern ensures that only one instance of the specified MonoBehaviour type exists within the Unity scene.

## Installation

To integrate `SingletonBehaviour` into your Unity project, follow these steps:

1. Copy the `SingletonBehaviour.cs` file into your Unity project's scripts directory.
2. Ensure that the MonoBehaviour-derived class you want to treat as a Singleton is placed in the Unity scene.

## Usage

### Singleton Instance

The Singleton instance can be accessed using the static `Instance` property. If no instance exists, it will create one as needed.

```csharp
// Access the Singleton instance
MyMonoBehaviourSingleton instance = SingletonBehaviour<MyMonoBehaviourSingleton>.Instance;
```

### Example

```cs
using UnityEngine;

namespace YourNamespace
{
    /// <summary>
    /// Example of a MonoBehaviour-derived class using the Singleton pattern.
    /// </summary>
    public class MyMonoBehaviourSingleton : SingletonBehaviour<MyMonoBehaviourSingleton>
    {
        // Add your MonoBehaviour-specific code here
    }
}
```

### Notes

* The Singleton instance is created if it does not already exist when accessed.
* The Singleton instance is initially searched for using FindObjectOfType<T>().
* If no instance is found, a new GameObject container is created with the name of the MonoBehaviour type, and the Singleton instance is added to it as a component.