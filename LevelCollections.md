This script provides a way to get the current level id or collection for both level 1 and 2.

<details>

<summary>
Code
</summary>

```csharp
public static class LevelCollections
{
    public static string[] Level1 = new string[] { "Level_1A", "Level_1B" };
    public static string[] Level2 = new string[] { "Level_2A", "Level_2B" };
    
    public static bool CheckSceneInCollection(string sceneName)
    {
        if (Level1.Contains(sceneName) || Level2.Contains(sceneName)) return true;
        else return false;
    }
    
    public static string[] GetCollectionNameFromScene(string sceneName)
    {
        if (Level1.Contains(sceneName)) return Level1;
        else if (Level2.Contains(sceneName)) return Level2;
        else return null;
    }
    
    public static int GetLevelIDFromSceneName(string sceneName)
    {
        if (Level1.Contains(sceneName)) return 1;
        else if (Level2.Contains(sceneName)) return 2;
        else return 0;
    }
}
```

</details>

---

This system currently provides 3 functions.

1. `CheckSceneInCollection` which returns a `bool`. This returns `true` if the scene name is in one of the collection.
1. `GetCollectionNameFromScene` which returns `string[]`. The returned value are a collection of the scenes that make up that level.
1. `GetLevelIDFromSceneName` which returns `int`. This returns the ID for the level, so level 1 is 1 and level 2 is 2.
