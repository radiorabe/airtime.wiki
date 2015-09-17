# Configurable Default Playlist Specification

## Summary and Rationale

The purpose of this feature is to allow stations to configure a default
playlist that is to be used instead of playing noise() in ls_script.liq
when no show has been configured. It will open up Airtime to a lot of
users that want to fallback to a playlist when no shows have been scheduled.

We will not be using this feature to schedule "random" shows that run for long times. We want to use it to ensure that there is still some playout when open-ended shows end too early or when the handover between two shows isn't as seamless as intended. As such our focus is on having an emergency fallback and not a turnkey solution for implementing a poor-mans-randomized-radio-statio.

## Requirements

An admin can define a default playlist to be used instead of noise()
If a playlist has been defined it gets used instead of white noise.
The fallback can either be a playlist, stream or a smart playlist
The default playout needs to work without interfering with scheduled
shows, even when they get scheduled on short notice.

## Work Breakdown Structure

* Configure default Playlist on Preferences Panel
  - ability to choose a default playlist, smart playlist or stream as fallback
* Default Playback in the playout Engine
  - pypo must notice when liquidsoap would play silence
  - it should then consult the default playlist setting and start queuing stuff from it into the default playout queue
  - dependant on the type of default playlist we react differently
    * standard playlist :point_right: start playing the list from top to bottom in loop-mode and switch back to the programmed schedule as soon as something scheduled is reached
    * smart playlist :point_right: start playing stuff from smart playlist according to playlist rules. Tries to schedule stuff that fits into the block we need to fill until the next scheduled show starts
    * stream :point_right: play a stream until the next scheduled show starts
  - When a show is scheduled the show should never start late. The default playlist feature will either have to look ahead when scheduling default items or it could just switch to the scheduled show when the time is ready.
* UI
  - now playing should reflect what song is currently playing
  - display of next track is subject to availability, ie. in the default playlist case we might just leave the info empty, but smart lists will have some info
  - a clear indicator that shows that the fallback playlist is running (in the on air stuff at the top of the page)

## Appendix A:

* [preliminary implementation of preference ui changes](https://github.com/sourcefabric/airtime/compare/2.5.x...radiorabe:feature/fallback-playlist)