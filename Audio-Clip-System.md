This system has two parts: the clip fetcher and the clip storage.

# Audio Clip Collection [`AudioCollectionSO`]

What is this? Well, this is how we can store and organise audio clips.

This is a scriptable object, which means it's another way to store data.

![image](https://github.com/user-attachments/assets/65629bda-303e-4710-be99-4033e35d9f09)

You can see that the whole collection is under the variable `Collection Name` which is `EnemyMelee`. It is important to note that you do not include any periods `.`

![image](https://github.com/user-attachments/assets/0d8ac885-fa7e-49f5-a82d-71f8b54c6e04)

Then, inside the collection / dropdown, you can add new items; each item accepts a name and an audio clip to associate with that name.

Again, you mustn't add any periods `.` in the names.

The reason why the clips are broken into individual collections is so that different teams can work on their scriptable object or, in this case, their audio collection without causing merge conflicts.

---

Please navigate to Assests > Design > Audio to create the scriptable objects and not the programming folder. The ones in the images were used for testing.

![image](https://github.com/user-attachments/assets/259e177d-054a-4323-a61b-cd8f6124a048)

To create a new collection, right-click in the project view where there is space or click the plus icon.

Then click create > audio system > audio collection so

![image](https://github.com/user-attachments/assets/8555ce6e-7842-4b65-9f12-96f472458088)
![image](https://github.com/user-attachments/assets/5edc0ac0-cca5-4b5a-a8bf-efdd0ce0218f)

You just need to add the collection to the clip fetcher on the persistent scene. More on that further down the doc.


# The audio clip fetcher [`AudioClipFetcher`]

We have a way to store the clips and associate names with them, but how do we get them? This is where the audio clip fetcher comes in.

This is a singleton that is attached to the persistent object on the root scene. So you can call it with ease.

There is only one function called `GetClipFromKey(string key)`, and it returns an `AudioClip`; keep in mind that it can return null too.

The key is written like this: `CollectionName.ClipName`. I will use the image as an example, so if we were trying to get the audio clip woosh or with the associated name `Attack` in the collection `MeleeAudio`, the key will be `MeleeAudio.Attack`.

<details>
<summary>GetClipFromKey code</summary>

> Notice how the key is broken along periods; this is why you don't include them in the names.

```csharp
    public AudioClip GetClipFromKey(string key)
    {
        string[] keys = key.Split('.');
        
        AudioCollectionSO foundCollection = null;
        
        // find the collection on the list.
        foreach (var collection in audioCollection)
        {
            if (collection == null)
            {
                Debug.LogError("There is a null collection, please remove it!", this);
                continue;
            }
            
            if (collection.CollectionName == keys[0])
            {
                foundCollection = collection;
            }
        }
        
        // find the clip on that collection
        foreach (var audioData in foundCollection.audioCollection)
        {
            if (audioData.audioClip == null)
            {
                Debug.LogError($"There is no clip on {gameObject.name} > {foundCollection.CollectionName} > {audioData.clipName},"
                + "please add a audio clip or remove the item from list", this);
                continue;
            }
            
            if (audioData.clipName == keys[1])
            {
                return audioData.audioClip;
            }
        }
        
        return null;
    }
```

</details>

---

If you made a new audio collection, you will need to add it to the list on the clip fetcher on the persistent object in the persistent scene.

So first is open the persistent scene.

Next, locate the game object called `PersistantObject` and click on it.

On the inspector, look for the `AudioClipFetcher` component.

![image](https://github.com/user-attachments/assets/a902cf19-a8b2-4b2d-bac2-84ee7ed49167)

On the collection, click the plus icon.

![image](https://github.com/user-attachments/assets/05a5dfb2-df04-4134-9b44-76de2847fda8)

Now, drag in your new collection.

![image](https://github.com/user-attachments/assets/ddfba984-67a0-4be2-82fb-fdfc55e3e134)

Now, when you call the function with the correct key, it should get the correct audio file.
