# Adventure Breeze remote config (switch-off file)

`config.json` is the file the app reads at launch from `BreezeConfig.remoteConfigUrl`
(https://raw.githubusercontent.com/JycosDev/adventurebreeze-config/main/config.json), cached on the device; the app
works without it. Same arrangement as `JycosDev/bumperbowlingbreeze-config`. The kit's `RemoteConfig.cs` reads `features[]`.

- `features[].id` is a product id. Adventure Breeze sells one thing: `com.jycos.adventurebreeze.gate` ("Beyond the
  Gate", the second half of the adventure). `enabled: false` makes its Store row, and the card at the captain's key,
  read `notice` (default "Temporarily unavailable") with the button disabled, so nobody can buy while a problem is
  open. Owners keep what they bought: the game only looks at entitlements, so the switch stops sales, not play.
- `message` is shown once on the home screen when non-empty.
- raw.githubusercontent caches for about five minutes; devices pick a change up on their next launch.

Nothing here affects prices, and the request carries nothing about the player or the device.
