# Singleton<T>

A scene-based singleton base class for Unity. The first instance to wake up wins, and any duplicate destroys its own GameObject.

## Usage

Inherit from `Singleton<T>`, passing your own class as `T`, and attach it to a GameObject.

```csharp
using UnityEngine;
using benjohnson;

public class AudioManager : Singleton<AudioManager>
{
    [SerializeField] private AudioSource sfxSource;

    protected override void Awake()
    {
        base.Awake();
        if (instance != this) return; // duplicate: skip setup

        // one-time setup goes here
    }

    public void Play(AudioClip clip) => sfxSource.PlayOneShot(clip);
}
```

Call it from any other script:

```csharp
using UnityEngine;
using benjohnson;

public class Coin : MonoBehaviour
{
    [SerializeField] private AudioClip pickupSound;

    public void Collect()
    {
        AudioManager.instance.Play(pickupSound);
        Destroy(gameObject);
    }
}
```

## Persisting across scenes

Enable **Dont Destroy On Load** in the Inspector. The object is detached from its parent and kept when new scenes load. Leave it off if the object lives in an additively loaded scene that is never unloaded.

## Rules for subclasses

- If you override `Awake`, call `base.Awake()` first, then return early if `instance != this`. Destruction is deferred, so a duplicate otherwise keeps running your code.
- A duplicate's `OnEnable` and `OnDisable` also run, so apply the same check there if needed.
- If you override `OnDestroy`, call `base.OnDestroy()` so `instance` gets cleared.

## Caveats

- `instance` is `null` if no object of that type has woken up, or after it has been destroyed. It is never created automatically.
- Another script's `Awake` may run before the singleton's. Access `instance` from `Start` or later, or set the script execution order.
- A duplicate destroys its **whole GameObject**, including other components and children.