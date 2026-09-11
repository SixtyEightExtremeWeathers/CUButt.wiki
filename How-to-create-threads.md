For every trigger in your mod, you need to register a thread. This **MUST** be done in the `Awake()` method of your mod.

```csharp
CUButtAPI.CreateThread(string name, float priority)
```

The following threads are currently available in the mod:

```csharp
ThreadManager.AddThread("pain", 0);
ThreadManager.AddThread("wholesome", 99);
ThreadManager.AddThread("death", 100);
ThreadManager.AddThread("bleeding", 0);
ThreadManager.AddThread("radiation", 1);
ThreadManager.AddThread("ecg", 2);
ThreadManager.AddThread("stamina", 0.142f);
ThreadManager.AddThread("painspike", 0);
ThreadManager.AddThread("earthquake", 0);
ThreadManager.AddThread("electricity", 0);
ThreadManager.AddThread("falling", 0.577f);
ThreadManager.AddThread("explosion", 0.343f);
ThreadManager.AddThread("soundcannon", 0);
ThreadManager.AddThread("soundcannon_blocked", 0.928f);
```
