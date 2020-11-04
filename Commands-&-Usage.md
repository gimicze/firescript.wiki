# Commands & Usage
Here I'll try to explain what each of the commands available does and which arguments they need.
## Starting a fire
There are currently two options on how to create a fire.
1. Create a fire at your location instantly.
2. Pre-define a fire and start it later on.
### Creating a fire at your location
`/startfire <spread> <chance> <dispatch>` *Starts a fire at the issuer's location*
- `<spread>`: **0 - ∞** (but stay low, for the sake of the server and your machine) - *how many times can the fire spread?* - leave it at 0 if you only want one flame to be created.
- `<chance>`: **0 - 100** - *how many chances out of 100 does the fire spread?* (not exactly percentage)
- `<dispatch>`: **true** / **false** (default: false) - *should the script trigger dispatch?*

  **Returns:** fireID - *Note that the identifier is required to stop one specific fire.*

### Pre-defining a fire and then starting it
First, we need to register a new fire configuration ("registered fire").

`/registerfire <dispatch>` *Registers a new pre-defined fire*
- `<dispatch>`: **true** / **false** (default: false) - *should the script trigger dispatch when the fire gets started? (dispatch coords will be set to the coords where this command was triggered)*

  **Returns:** registeredFireID - *Note that the identifier is required to stop one specific whole registered fire.*