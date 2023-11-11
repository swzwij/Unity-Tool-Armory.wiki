## Overview

`HealthData` is a Unity C# class designed to manage health-related data for game characters or entities. It includes functionality for tracking health, handling damage, and managing related events.

## Installation

To use `HealthData` in your Unity project, follow these steps:

1. Copy the `HealthData.cs` file into your Unity project's scripts directory.

## Usage

### Properties

| Property       | Description                                           |
| -------------- | ----------------------------------------------------- |
| `Health`       | The current health of the entity.                     |
| `MaxHealth`    | The maximum health of the entity.                      |
| `HasMaxHealth` | Indicates whether the entity has reached max health.   |
| `IsDead`       | Indicates whether the entity is dead.                 |
| `IsHit`        | Indicates whether the entity is being hit.            |

### Events

| Event       | Description                                           |
| -------------- | ----------------------------------------------------- |
| `OnHealthChanged` | Event triggered when the entity's health changes.|
| `OnHealthAdded`   | Event triggered when health is added to the entity.|
| `OnDamageTaken`   | Event triggered when the entity takes damage.|
| `OnDeath`         | Event triggered when the entity dies.|
| `OnResurrected`   | Event triggered when the entity is resurrected.|

### Methods
| Method       | Description                                           |
| -------------- | ----------------------------------------------------- |
| `AddHealth` | Adds health to the entity. Handles over-healing if allowed.|
| `TakeDamage`   | Inflicts damage on the entity.|
| `Resurrect`   | Resurrects the entity with the specified health amount.|
| `Kill`         | Marks the entity as dead.|
| `DestroySelf`   | Destroys the GameObject associated with this entity.|