## I'm getting an Entitlement Error

Newly installed games will give you an `Entitlement check failed` error until you reboot the Oculus service, quickest way to do that is through Oculus Home by going to `Settings > Beta > Restart Oculus`.

## I'm getting an error saying "Failed to terminate 'vrcompositor.exe'"

This happens when you start the Revive Dashboard before starting SteamVR. Go to your task manager and kill all instances of `ReviveOverlay.exe` or just reboot your PC. Next time, start SteamVR and check if the Revive Tab is present. If it is not then start the Revive Dashboard from the start menu *while keeping SteamVR running*.

## My position in the game is incorrect

If you keep the system button pressed on your Vive controller you should get a menu that allows you to reset your seated position. If this option is not present, then the game has not been detected as a seated experience.

For those games you should try pressing the Back button or both Thumbsticks on the Xbox controller to attempt a recenter. When a game triggers a recenter it will be detected by Revive as a seated experience. 

## I can't skip the first-time setup in Oculus Home

You should press Skip before entering the first-time setup or else you will get stuck.

To reset Oculus Home so you can skip the first-time setup follow these steps:

1. Uninstall Oculus Home.
2. Delete the `%APPDATA\Oculus` folder.
3. Reinstall Oculus Home.

## Where can I find the Revive Dashboard?

By putting on the headset and pressing the system button on the Vive controller. You should have multiple tab icons at the bottom, one of those will be the Revive dashboard.

If the Revive dashboard icon is missing, go to the start menu on your desktop and look for the Revive Dashboard application. If you still can't get it to work go to the SteamVR Settings in your status monitor and in the Applications tab make sure the Revive Dashboard is checked.

## Clicking the game in the Revive Dashboard doesn't do anything

Some games may not start due to the dashboard not properly detecting their location. If a game doesn't start try following the instructions for [Standalone Games](https://github.com/LibreVR/Revive#standalone-games) instead.

## The Revive Dashboard is empty

No games were detected, you need to install games from Oculus Home. If this issue persists, you should try reinstalling Oculus Home.

## How can I use my Vive controllers as an Oculus Touch or Oculus Remote?

Refer to the [controllers section](https://github.com/LibreVR/Revive#controls) of the ReadMe.