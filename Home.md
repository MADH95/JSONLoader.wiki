# Jsonloader Wiki

## Generators
Heres a List of Generators for JSONLoader and a bunch of good stuff to go along with it:

| Generator | File Extension | Link | Extra Stuff |
|:-|:-|:-|:-|
| Starter Decks | _deck.jldr2 | https://tinyurl.com/StarterDecksJsonV3 |
| Cards | .jldr2 | https://tinyurl.com/JsonCardMaker5 |
| Boss Dialouge | .bd | https://tinyurl.com/BDGenerator | Requires: https://inscryption.thunderstore.io/package/KellyBetty/JSON_Boss_Dialogue/ |
| Mod Manifests | .json | https://tinyurl.com/EasyuseManifestMakerTS | Required for uploading your mod to Thunderstore |
| Tribes | _tribe.jldr2 | https://tinyurl.com/TribeSchema2 |
| Encounters | _encounter.jldr2 | http://tinyurl.com/JsonEncountersV5 |
| Animated Portraits | .json | https://tinyurl.com/Animjsons | Requires: https://inscryption.thunderstore.io/package/KellyBetty/SpritesheetAPI/ |
| Gramophone Tracks | _gram.jldr2 | https://tinyurl.com/GramophoneJLDR2 |
| Talking Cards | _talk.jldr2 | https://tinyurl.com/TalkingCardJSON |
| Sigils | _sigil.jldr2 | https://tinyurl.com/IKnowWhatImDoingConfigils4 |
| Custom Card Packs | .jlpk | https://tinyurl.com/jlpkgen2 |

### Extra Stuff:

All Enums (Including mods): https://github.com/SaxbyMod/SabyModEnums/wiki

Configils Wiki: https://docs.google.com/document/d/1QLAfomaTcatm-foU2P1ZoqGQFFvhCfmEnN4jIxAWceQ/edit?usp=sharing

For those using animated portraits i recommend making a Gif in https://www.pixilart.com/draw and downloading as sprite sheet! 

## Cards:

Cards are a relatively simple thing to make in JsonLoader you just need to make a new `.jldr2` file in your plugins folder and enter a json with the following fields:

| Field | Is Required? | Field Type | What does this do? |
| - | - | - | - |
| name | ✅ | String | This is your in code name for the card Usually it wont be displayed on the card unless you dont have a `DisplayedName` Set. You are not allowed Spaces here. |
| modPrefix | ❎ | String | This is basically how the game differentiates your card from the base game or another mods. You are not allowed spaces here. |
| displayedName | ❎ | String | This is what your cards name is From the Players view such as on the card within the game. |
| description | ❎ | String | This will be what leshy says upon introducing your card for the first time. |
| metaCategories | ❎ | String-Array | This is how you set where your card appears if left empty your card wont show up in any pools. The Meta-Categories that can be entered are the Following: `ChoiceNode`, `TraderOffer`, `Part3Random`, `Rare`, `GBCPack`, and `GBCPlayable`. |
| cardComplexity | ❎ | String | This is used during Act 1 to determine how Late in the game the card will be shown. The Options available: `Advanced`, `Intermediate`, `Simple` and `Vanilla`. |
| temple | ❎ | String | Determines which scrybe this card belongs to Mainly for use in Act 2. The Options Available: `Nature`, `Tech`, `Undead` and `Wizard`. |
| baseAttack | ❎ | Integer | Determines how much attack your card has lowest allowed is 0 Attack. |
| baseHealth | ❎ | Integer | Determines how much health your card has lowest allowed is technically 1. |
| hideAttackAndHealth | ❎ | Boolean | Determines whether cards Attack and Health should be shown. |
| bloodCost | ❎ | Integer | Determines how much blood this card costs. |
| bonesCost | ❎ | Integer | Determines how many bones this card costs. |
| energyCost | ❎ | Integer | Determines how much Energy this card costs. |
| gemsCost | ❎ | String-Array | Determines which Mox/Gems this card costs and how many. Options available: `Blue`, `Green` and `Orange` |
| specialStatIcon | ❎ | String | Determines what stat icon is shown on the card can be vanilla or mod-added. |
| tribes | ❎ | String-Array | Determines what tribes this card has applied can be vanilla or mod-added. |
| traits | ❎ | String-Array | Determines what traits this card has applied can be vanilla or mod-added. |
| specialAbilities | ❎ | String-Array | Determines what Special-Abilities this card has applied can be vanilla or mod-added. |
| abilities | ❎ | String-Array | Determines what Abilities this card has applied can be vanilla or mod-added. |
| evolveIntoName | ❎ | String | Determines what card this evolves into when it has/gains the `Evolve Ability`. Must be the Code name of the card can be from vanilla or a mod. |
| evolveTurns | ❎ | Integer | Determines how many turns a card takes to `Evolve`. |
| defaultEvolutionName | ❎ | String | Determines what this cards name becomes if it doesnt have a card to evolve into a vanilla example of this is how the `Dam` card becomes a `God Dam` when it `Evolves`. 
| tailName | ❎ | String | Determines what card is placed when this card `Looses its tail`. Must be the cards In code name. |
| tailLostPortrait | ❎ | String | Determines what this card's portrait becomes when it ends up `Losing it's tail`. The image must be of this size: 114x94. |
| iceCubeName | ❎ | String | Determines what this card turns into when it is broken out of the `icecube`. the name must be its in code name. |
| flipPortraitForStrafe | ❎ | Boolean | Determines whether this card flips its portrait upon moving the direction it strafes in. |
| onePerDeck | ❎ | Boolean | Determines whether or not this card may be obtained once in your deck. |
| appearanceBehavior | ❎ | String-Array | Determines what Appearence Behavior this card has can be from a Mod or the base game. |
| texture | ❎ | String | Determines what this card's portrait is in 3D based acts. Size of the image must be: 114x94. |
| emisionTexture | ❎ | String | Determines what image gets overlayed when per example a card's abilities gets transfered onto it. Image size is 114x94 |
