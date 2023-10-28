Welcome to the ruleset specification. Only 2 years late!

There are three main parts of rulesets that need specification:
1. The ruleset header
2. Card definitions
3. Side deck definition

This is an abbreviated version the *IMF Competitive* ruleset at the time of writing (there's more explanation underneath this wall of json I promise)
```json
{
        "ruleset": "IMF Competitive v0.36",
        "portrait": "portraits/Stoat",
        "description": "Opinionated balance by the dev\nThe original ruleset for this game.\nIncludes custom cards",

        "hammers_per_turn": 1,
        "ant_limit": 2,
        "deck_size_min": 1,
        "max_commons_main": 4,
        "max_commons_side": 10,
        "num_candles": 2,
        "variable_attack_nerf": false,
        "allow_snuffing_candles": true,
        "opt_actives": false,
        "enable_backrow": false,
        "cards": [
                {
                        "name": "Starvation",
                        "sigils": [
                                "Repulsive"
                        ],
                        "attack": 1,
                        "health": 1,
                        "banned": true
                },
                ...
        ],
        "side_decks": {
            "10 Squirrels": {
                "type": "single",
                "card": "Squirrel",
                "count": 10
            },
            ...
```

### Ruleset Header
All of the tags above `"cards"` are mandatory, and specify the 'rules' part of the ruleset. 

* `ruleset`, `portrait` and `description`: the ruleset's name, icon and description in the ruleset selector menu. **Type: `string`**.
* `hammers_per_turn`: the number of times players can use the hammer each turn. Set this to 0 to disable the hammer entirely, or -1 to grant unlimited hammer use. Type: `number`.
* `ant_limit`: The maximum attack a card with the `ant` attack type can gain from other ants on the board. To change the starting attack value of an `ant` card, change its attack value (e.g. -1 to start with 0 atk, as it counts itself for the bonus). **Type: `number`**.
* `deck_size_min`: Minimum number of cards needed in a player's deck to play a multiplayer match. **Type: `number`**.
* `max_commons_main`: Maximum number of copies of the same common card in a player's main deck. **Type: `number`**.
* `max_commons_side`: Maximum number of copies of the same common card in a player's side deck (applies to draftable side decks only). **Type: `number`**
* `num_candles`: Number of lives given to each player at the start of a duel. **Type: `number`**.
* `variable_attack_nerf`: Cards with special attack values (e.g. ants, green mage) only deal 1 damage when attacking directly. **Type: `boolean`**.
* `allow_snuffing_candles`: Players can click on their candles to snuff one and gain a "Greater Smoke" card. At the moment the card must be named "Greater Smoke" in rulesets where this is used. **Type: `boolean`**.
* `opt_actives`: Each players' cards with active sigils may only be activated once per turn each. **Type: `boolean`**.
* `enable_backrow`: WIP implementation of the queue system from vanilla inscryption. **Type: `boolean`**.

### Card Definitions
Most card tag are optional and can be omit to use default.

`name`<br>
Type: `string`<br>
Name of the card.

`attack`<br>
Type: `number`<br>
Attack/power value of the card.

`health`<br>
Type: `number`<br>
Health value of the card.

`pixport_url` `optional`<br>
Type: `string`<br>
The card custom portrait url. 

`description` `optional`<br>
Type: `string`<br>
Description of the card

`blood_cost` `optional`<br>
Type: `number`<br>
Blood cost of the card.

`bone_cost` `optional`<br>
Type: `number`<br>
Bone cost of the card.

`energy_cost` `optional`<br>
Type: `number`<br>
Energy cost of the card.

`mox_cost` `optional`<br>
Type: `[("Green" | "Orange" | "Blue"), ("Green" | "Orange" | "Blue"), ("Green" | "Orange" | "Blue")]`<br>
Mox cost of the card.

`sigils` `optional`<br>
Type: `string[]`<br>
Sigils of the card. **IF A CARD ALREADY HAVE A ACTIVE SIGIL, OTHER SIGIL RENDERING WILL BE SKIP**

`active` `optional`<br>
Type: `boolean`<br>
Make card sigil active sigil. **ONLY SET TO `true` IF THE CARD HAVE A ACTIVE SIGIL**

`atkspecial` `optional`<br>
Type: `"mox" | "green_mox" | "mirror" | "ant"`<br>
Give the card variable attack power

`conduit` `optional`<br>
Type: `boolean`<br>
Make the card conductive

`rare` `optional`<br>
Type: `boolean`<br>
Make the card rare.

`banned` `optional`<br>
Type: `boolean`<br>
Make the card undraftable in main deck.

`nohammer` `optional`<br>
Type: `boolean`<br>
Make the card unhammerable.

`nosac` `optional`<br>
Type: `boolean`<br>
Make the card unsacable.

`song` `optional`<br>
Type: `string`<br>
Song to play when playing the card. **ONLY WORK IF THE CARD HAVE THE `Music Player` SIGIL**.

`evolution` `optional`<br>
Type: `string`<br>
Name of the card to turn into after transforming. **ONLY WORK IF THE CARD HAVE THE `Fledgling`, `Frozen Away` or `Transformer` SIGIL**.

`left_half` `optional`<br>
Type: `string`
Name of the card left half after splitting. **ONLY WORK IF THE CARD HAVE THE `Thick` SIGIL**.

`right_half` `optional`<br>
Type: `string`
Name of the card right half after splitting. **ONLY WORK IF THE CARD HAVE THE `Thick` SIGIL**.