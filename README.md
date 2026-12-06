# Gambling Machines

StarfallEx arcade cabinets for Garry's Mod. Each cabinet comes in an Economy and a Casino Chips edition.

- **Economy/** uses the server's in-game economy for bets and payouts.
- **Casino Chips/** uses the shared Casino Chip Trader.
- **chip_trader.txt** is the trader required by the Casino Chips edition.

Both editions include the multigame cabinet, Scratch Off, Plinko, Slots, Dice, Roulette, Blackjack, Pachinko, Double or Nothing, and Crate Opening.

## In-game setup

Copy the chip files for the edition you want into Garry's Mod's `garrysmod/data/starfall/Gambling` folder. Keep the Casino Chips edition in a subfolder if installing both editions. Spawn the cabinet with the Starfall Processor tool. If the chip cannot spawn a screen, link a Starfall screen manually.

For Casino Chips, spawn one `chip_trader.txt` with the same owner as the cabinets and grant its required permissions. For either edition, grant file permissions on the owner's client to enable saved arcade win history.

The cabinet owner can run free simulations, view Win history, and take a cabinet out of service. Finish paid rounds before reuploading a cabinet.
