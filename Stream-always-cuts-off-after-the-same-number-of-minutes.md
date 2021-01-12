This can be caused by Plex cutting out the dizqueTV session thinking it is inactive. Possible workarounds:

- In plex server settings (under Network) set `Terminate Sessions Paused for Longer Than` to a large value.
- Or enable dizqueTV's option `Send play status to Plex` in Plex settings tab.

  - This setting will make programs appear as watched in plex and partially watched programs will appear on-deck. But this can be avoided if you configure a different Plex user for dizqueTV (then you can use dizqueTV plex server settings to change the access token so that it uses the other user's access token)