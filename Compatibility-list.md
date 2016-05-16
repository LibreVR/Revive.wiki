This is a community compatibility list, not an official list of supported games. Your mileage may vary.

Feel free to edit this page and add your own results.

# Oculus Home

Newly installed games will give you an `Entitlement check failed` or similar error until you reboot the Oculus Runtime Service, quickest way to do that is opening a command prompt and entering these commands:

```
OVRServiceLauncher -stop
OVRServiceLauncher -start
```

## Working
- BlazeRush
- Boursin Sensorium Virtual Reality Experience
- Chronos
- Dreamdeck
- Esper 2
- Farlands
- Fly to Kuma
- Henry
- LOST
- Lucky's Tale
- Pinball FX2 VR (please confirm working with comment in issue #72, it's not working for two of us)
- Smashing the Battle
- Technolust
- The Body VR
- The Climb 
 - Don't change the ingame graphic options or it crashes!
- The Rose and I (though an HTC Vive version is available on Steam)
- Dreadhalls
- VR KARTS
- VRIDEO

## Partially working
- Defense Grid 2
 - Freezes at random instances.
- I Expect You to Die (use Revive AND follow directions here to update game: https://www.reddit.com/r/oculus/comments/4h45kj/how_to_run_sdk_08_unity_games_on_sdk_13_without_a/). This procedure replaces the OVR plugin in the data folder. After launching, look at first button dead center and place mouse cursor in same spot before clicking (mouse/gaze sync may need this occasional alignment).
- Pool Nation FX Lite
 - Scale too small, automatic camera changes: does not play well.

## Unplayable
- ADR1FT
 - Uses Denuvo anti-tamper technology.
- AirMech: Command
 - Doesn't output video/sound to headset [issue #65](https://github.com/LibreVR/Revive/issues/65)
- EVE: Valkyrie
 - Uses a launcher which conflicts with the ReviveInjector.
- Invasion!
- P.O.L.L.E.N.
 - Rendering bug in right eye, [issue #21](https://github.com/LibreVR/Revive/issues/21)
- Oculus Video
 - Requires OpenGL support, [issue #36](https://github.com/LibreVR/Revive/issues/36)


# Steam

## Partially working

- Project Cars
 - Suffers from pop-in issues, use official HTC Vive support instead.

# Standalone demos

## Working
- Visir 0.9
- War Thunder
 - Use the injector on `WarThunder\win64\aces.exe` and refuse to use the launcher.

## Unplayable

- NewRetroArcade-4.0.0
 - Has broken OpenVR support, doesn't use the Oculus SDK when SteamVR is running. Working for some people if Vive is changed to developer preset "Standing Scale."
