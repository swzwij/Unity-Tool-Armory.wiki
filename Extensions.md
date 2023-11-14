## Overview

This is a curated collection of extensions aimed at streamlining and augmenting the game development process within the Unity engine. These tools are designed to offer efficiency, flexibility, and additional functionality to developers, enabling them to create richer, more immersive experiences.

## Installation

To use an extension in your Unity project, follow these steps:

1. Copy the `ExampleExtensions.cs` file into your Unity project's scripts directory.

## Transform Extensions

| Method       | Description                                           |
| -------------- | ----------------------------------------------------- |
| `DestroyChildren`       | Destroys all child GameObjects of the specified Transform. |
| `ResetTransform`    | Resets the position, rotation, and scale of the specified Transform to their default values.|
| `SetXPosition`        | Sets the X position of a Transform. |
| `SetYPosition`        | Sets the Y position of a Transform. |
| `SetZPosition`        | Sets the Z position of a Transform.  |
| `SetXRotation`        | Sets the X rotation of a Transform in degrees.  |
| `SetYRotation`        | Sets the Y rotation of a Transform in degrees.  |
| `SetZRotation`        | Sets the Z rotation of a Transform in degrees.  |
| `SetXScale`        | Sets the X scale of a Transform.  |
| `SetYScale`        | Sets the Y scale of a Transform.  |
| `SetZScale`        | Sets the Z scale of a Transform.  |


## Vector Extensions

| Method       | Description                                           |
| -------------- | ----------------------------------------------------- |
| `SqrDistance`       | Calculates the square distance between two points in 3D space. |
| `SetX`    | Sets the X axis of a Vector3 / Vector2 to the specified value.|
| `SetY`    | Sets the Y axis of a Vector3 / Vector2 to the specified value.|
| `SetZ`    | Sets the Z axis of a Vector3 to the specified value.|

## Gameobject Extensions

| Method       | Description                                           |
| -------------- | ----------------------------------------------------- |
| `TryGetCachedComponent`       | Tries to retrieve a cached component of type T associated with the specified GameObject. If the component is cached, returns it; otherwise, fetches the component, caches it, and returns it. |
| `GetOrAddComponent`    | Gets the specified component of type T from the GameObject. If the component doesn't exist, adds it and returns it.|
| `HasComponent`    | Checks if a specified component is attached to the GameObject.|
