For triggers that depend on continuously changing states, you should use `SetSpeed`, which sets the vibration intensity immediately when called. `speed` is a value between `0` and `1`.

```csharp
CUButtApi.SetSpeed(float speed, string threadName)
```

For one-time events, use `AddSpeedSequence`. It adds as many intensity values to the queue as there are values in `sequence`. Each value represents 100 ms of vibration.

```csharp
CUButtAPI.AddSpeedSequence(List<float> sequence, string threadName)
```

There is also a function that generates a vibration pattern based on checkpoints defined by you. The method returns a `List<float>`, which should then be passed to `AddSpeedSequence`.

```csharp
PatternGenerator.CreateImpulse([
    new Checkpoint { time = 0.1f, strength = 1f, interpolation = Interpolation.Smooth },
    new Checkpoint { time = 1.0f, strength = 0.3f, interpolation = Interpolation.Linear },
    new Checkpoint { time = 2.0f, strength = 1.0f, interpolation = Interpolation.Linear },
    new Checkpoint { time = 3.0f, strength = 0f, interpolation = Interpolation.Smooth }
]);
```

This code creates a pattern that quickly rises to maximum intensity, smoothly decreases to 30%, then linearly rises back to maximum intensity and finally linearly decreases to zero at the 3-second mark.
