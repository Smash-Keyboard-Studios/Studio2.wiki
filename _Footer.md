# How to use the UI Manager

Refer the UI Manager with **UIManager.Instance**.

## Variables to use in other Scripts
**UIManager.Instance.inGameMenu** - this is a boolean that is set to whether the game menu is open or not.
**UIManager.Instance.inDialogueMenu** - this is a boolean that is set to whether the dialogue menu is open or not.

# How to use the Audio Manager

Refer the Audio Manager with **AudioManager.Instance**.

The Audio Manager contains an array of **audio libraries**. 
**Audio library** is a class created in this manager which contains a string for the _clip name_, and an array of _audio clips_ associated with that clip name. 

A specific **audio library** is called from the _clip name_ associated with it.
You can choose to play a random audio clip from the audio library, 
Or play a specific audio clip - by adding the clip's index in the array as a parameter when playing audio

## How to play Audio
AudioManager.Instance.PlayAudio(bool looping, bool loopFromStart, AudioSource audioSource, string clipName)
 - plays random audio clip associated with the clipName
AudioManager.Instance.PlayAudio(bool looping, bool loopFromStart, AudioSource audioSource, string clipName, int ClipIndex)
 - plays the audio clip at clipIndex from the audio associated with the clipName
AudioManager.Instance.StopAudio(AudioSource audioSource)
 - stops any audio playing from audioSource