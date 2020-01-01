These are all functions related to playing, stopping, and modifying audio in-game.

### ``PlaySound(string FileName[, int Volume, int Pitch, int StartTime])``

The PlaySound function is the most basic method of playing an audio file. It simply creates the audio with the settings provided and plays it. This function offers no way of referring back to it later to re-start it, modify any settings, or stop it. This is less expensive than using audio channels.

# Audio Channels
Audio channels are the primary method of creating audio in sinkmod that can be referenced later on in your code. This means you can create a sound file, play/stop it at any time, and modify it's settings.

### ``CreateAudioChannel(string FileName)``

**Returns:** ``int ChannelNumber``
This function spawns an audio component and adds it to an internal array that can be referenced later on. ChannelNumber will need to be saved in order for the sound to be called back later.
Example:
```lua
local ImportantSound = CreateAudioChannel("beep.ogg")
SetAudioVolume(ImportantSound, 0.5)
PlayAudio(ImportantSound)
```
The above code will create the audio channel as ImportantSound, which will become the saved audio's index inside said internal array. This value can then be called back with the functions listed below and modified.

### ``PlayAudio(int ChannelNumber[, float StartTime])``
Begins playback of an audio channel with the specified ChannelNumber and at the specified start time.

### ``StopAudio(int ChannelNumber)``
Stops playback of an audio channel with the specified ChannelNumber.

### ``SetAudioVolume(int ChannelNumber, float Volume)``
Sets the volume of the specified audio channel.

### ``FadeInAudio(int ChannelNumber, float Duration, float ResultVolume)``
Increases the volume on a linear scale from the current volume to the ResultVolume in the length specified.

### ``FadeOutAudio(int ChannelNumber, float Duration, float ResultVolume)``
Decreases the volume on a linear scale from the current volume to the ResultVolume in the length specified.

### ``SetAudioPitch(int ChannelNumber, float Pitch)``
Sets the pitch of the specified audio channel.

### ``SetLowPassFilter(int ChannelNumber, bool Enabled[, float Frequency])``
Applies a low pass filter to the audio, attenuating any frequencies above the specified Frequency value.

### ``DestroyAudio(int ChannelNumber)``
Permanently destroys the audio channel.

# Raw Frequencies

### ``CreateRawFrequency(str WaveType, float Frequency, float Amplitude)``

**Returns:** ``int ChannelNumber``

This function is similar to CreateAudioChannel, but spawns a built-in sound file dependent on the values submitted.
Accepted WaveTypes (case insensitive) include: sine, square, and sawtooth. Frequency is entered as Hz, and amplitude entered as a normal volume value with 100% being 1. **The sound is immediately played once it has been spawned**.

You can then use the above audio channel functions to modify the audio after it is created. You can use SetAudioPitch() to change the frequency, but keep in mind the resulting value will be the pitch divided by 1000 as the base audio is set to 1000 Hz (so a pitch of 0.85 will be 850 Hz).