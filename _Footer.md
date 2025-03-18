# How to use the UI Manager

Refer the UI Manager with **UIManager.Instance**.

### Variables to use in other Scripts

**UIManager.Instance.inGameMenu** - this is a boolean that is set to whether the game menu is open or not.
**UIManager.Instance.inDialogueMenu** - this is a boolean that is set to whether the dialogue menu is open or not.

# How to use the Audio Manager

Refer the Audio Manager with **AudioManager.Instance**.

The Audio Manager contains an array of **audio libraries**. 
**Audio library** is a class created in this manager which contains a string for the _clip name_, and an array of _audio clips_ associated with that clip name. 

A specific **audio library** is called from the _clip name_ associated with it.
You can choose to play a random audio clip from the audio library, 
Or play a specific audio clip - by adding the clip's index in the array as a parameter when playing audio

### How to play Audio

AudioManager.Instance.PlayAudio(bool looping, bool loopFromStart, AudioSource audioSource, string clipName)
 - plays random audio clip associated with the clipName
AudioManager.Instance.PlayAudio(bool looping, bool loopFromStart, AudioSource audioSource, string clipName, int ClipIndex)
 - plays the audio clip at clipIndex from the audio associated with the clipName
AudioManager.Instance.StopAudio(AudioSource audioSource)
 - stops any audio playing from audioSource

### PlayAudio Parameters EXPLAINED

bool looping
 - true if the audio clip should loop (eg music), false if it's only being played once (eg attack sound)

bool loopFromStart
 - for looping audio only. if set the true the audio will play from the start of the clip, if false the audio will play from the same timestamp as the 
   last thing playing from the audio source (eg transition from non combat to combat music)

AudioSource audioSource
 - The audio source that the audio will play from

string clipName
 - this should be the string name that is associated with the audio library you are playing. 
   An _example _audio library could be called player attack, and would then contain multiple audio clips of the player attacking

int clipIndex
 - this is for taking a specific audio clip from an audio library. This will be the index of the audio clip within the array of clips in an audio 
   library. 
   An _example_ of using this would be calling player attack combos. you could call the first audio clip in the player attack audio library for the first 
   attack, then the second audio clip on the 2 combo, the third clip for the 3 combo, etc.