## packet-interval
 - Determines how long to wait between sending data packets. For example, the default value of 5 sends one packet every 5 ticks (or 0.25 seconds). Must be an integer > 0;
 - Default value: 5

## visibility opt-in
 - Whether or not players should be visible by default. If set to false, they are. If set to true, they must use the showself command before they become visible.
 - Default value: false

## persistent-visibility
 - Whether or not to save player visibility preferences. If set to true, they are saved to and loaded from a local file (hiddenplayer.db). If set to false, they are not saved and are cleared when the server shuts down.
 - Default value: false

## override-view
 - Enables the [overridevis](Permission-Nodes#openservermapoverridevis) permission node
 - Default value: false

## deny-view
 - Enables the [denyvis](Permission-Nodes#openservermapdenyvis) permission node
 - Default value: false

## transmit-spectators
 - Whether or not to transmit data about players in spectator mode
 - Default value: true