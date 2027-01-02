# Specs — index

The specs of what this repository does: the spec answers *why*, the code answers *what*. Paths and method are those of
GuestFlow ([specs/README.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/README.md)); a spec cited but absent here is one of GuestFlow.
Paths `server/src/plugins/…` and `client/src/plugins/…` are where GuestFlow lays this repository.

## site

- `google-vacation-rentals-feed` — plugin pushing prices and availability to Google Vacation Rentals (ARI feed, itineraries, accuracy check). Code: `server/src/plugins/google-vacation-rentals/index.js`, `server/src/plugins/google-vacation-rentals/ariXml.js`.
