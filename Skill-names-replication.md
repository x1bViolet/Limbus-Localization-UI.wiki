# Adding display of skill attributes
There are currently 2 folders for special files:
- `⇲ Assets Directory\[⇲] Limbus Images\Skills\[⇲] Display Info\Raw Json` — allocated for game data files. They can be found at Organized Assets Drive, [/Text/Json](https://drive.google.com/drive/folders/1RiPedCxRDQXRAy3koLw75kMRy_ebSfpB) path. File names usually contain 'skill' part: <img width="1006" height="631" alt="image" src="https://github.com/user-attachments/assets/92aa8201-274f-400c-8213-b8091594bcb7" />. Everything is recognized automatically, no additional actions are required with these files.
- `⇲ Assets Directory\[⇲] Limbus Images\Skills\[⇲] Display Info\Constructor` — in it you can create simple .json files with a lighter structure, it can be suitable for custom skills or whatever. Example with Cinq Assoc. East Section 3 Don Quixote third skill inside skills list:
  ```json
  {
    "(Name)": "Skill 3  — 「Prithee, let this be an enlightening bout」",

    "ID": 1031103,

    "Specific": {
      "Damage Type": "Pierce",
      "Action": "Attack",
      
      "Rank": 3
    },

    "Characteristics": {
      "Coins List": ["Regular", "Regular", "Regular", "Regular"],
      "Coins Type": "Plus",

      "Attack Weight": 1,
      "Level Correction": 3
    },

    "Upties": {
      "1": {
        "Coin Power": 3,
        "Base Power": 3,
        "Affinity": "Pride"
      },
      "4": {
        "Base Power": 4
      }
    }
  }
  ```
  Detailed explanation of the Constructor specifics is in the "Constructor" section.

# Icons and items association with localization
- `[⇲] Display Info\Raw Json` files
  Icon is associated with skill ID. Another icon can be referenced by the `"iconID"` property (string/int both) in the skill uptie. If referenced ID is `1030104_4`, program tries to find `1030104_4.png` file in `⇲ Assets Directory\[⇲] Limbus Images\Skills\Icons` folder (Any subfolders included), otherwise uses default icon from `⇲ Assets Directory\[⇲] Limbus Images\Skills\Icons\[⇲] Default`.
- `⇲ Assets Directory\[⇲] Limbus Images\Skills\[⇲] Display Info\Constructor` acts the same, but icon ID can be referenced by string `"Icon ID"` property in skill or uptie (Two variations from `⇲ Assets Directory\[⇲] Limbus Images\Skills\[⇲] Display Info\Constructor\Examples` files):
  - >「Cinq Assoc. East Section 3」 Don Quixote.json`
    <img width="825" height="350" alt="image" src="https://github.com/user-attachments/assets/d35042cc-fa51-4689-933d-cb28e3452f53" />

  - >「Cinq Assoc. East Section 3」 Don Quixote (ALT Without Upties).json`
    <img width="832" height="227" alt="image" src="https://github.com/user-attachments/assets/390ee1b8-9727-4ec0-b726-28efdd0cef0d" />

# Constructor
Files from this folder loads over IDs from Raw Json files. If the IDs match, the one from the Constructor folder will be selected (As in example with Don Quixote skills above).
IDs from constructor files being associated with localization files IDs.
Structure and values:
- `Basic Sample (Default Values).json` from `[⇲] Display Info\Constructor` folder (And possible values of each property):
  ```jsonc
  {
    "Skills Info": [
      {
        "ID": null, // int, must match the localization skill item id, icon is also by default associated with icon as "ID.png"

        "Icon ID": null,
        // string (Name of the file from '⇲ Assets Directory\[⇲] Limbus Images\Skills\Icons', not including .png extension)
        // "1031104_4" as example
        // Refers to: '⇲ Assets Directory\[⇲] Limbus Images\Skills\Icons\Limbus\Sinners\Identities\Don Quixote\Cinq Assoc. East Section 3\1031104_4.png'
        
        "Specific": {
          "Damage Type": "None", // string, Values: Blunt | Pierce | Slash
          "Action": "Attack",    // string, Values: Attack | Guard | Evade | Counter

          // Taken from here only if the skill does not have the "Upties" property!
          "Affinity": "None",    // string, Values: Wrath | Lust | Sloth | Gluttony | Gloom | Pride | Envy | None
          
          "Rank": 1,     // int, Values: 1 | 2 | 3, affects on frame form and copies amount
          "Copies": null // int, Custom copies amount, by default directly opposite to rank (Rank => Value: 1 => 3, 2 => 2, 3 => 1, other => 0)
        },

        "Characteristics": {
          // Set only positive values, minus coins set by "Coins Type" property
          "Coin Power": 0, // int, Taken from here only if the skill does not have the "Upties" property!
          "Base Power": 0, // int, Taken from here only if the skill does not have the "Upties" property!

          "Coins List": ["Regular"], // List with strings, represents a coins sequence, Values: "Regular" | "Unbreakable"
          // Combined example: "Coins List": ["Regular", "Unbreakable", "Regular", "Unbreakable"]

          "Coins Type": "Plus", // string, Values: "Plus" | "Minus", determines whether there should be a minus before the coin power number

          "Attack Weight": 1,   // int, amount of squares after 'Atk Weight' label
          "Base Level": 55,     // int, base level that is shown for the skill, 55 by default
          "Level Correction": 0 // int, value that is added to or subtracted from the Base Level, set a negative number for subtraction
        },

        "Attributes": {
          // bool is  true | false  values
          "Unobservable": false, // bool, set true to hide Coin and Base Power under the '?' symbol, and set level as "???"

          "Hide 'Copies'": false, // bool, disables copies amount displaying

          "Hide 'Base Power'": false, // bool, disables Base Power displaying
          "Hide 'Coin Power'": false, // bool, disables Coin Power displaying
          "Hide 'Base Level'": false, // bool, disables Base Level displaying (Atk Weight still visible)

          "Hide 'Attack Weight'": false, // bool, disables Atk Weight displaying

          "Show Affinity Icon": false,   // bool, enables affinity icon display before skill name, shows icon if affinity is defined correctly

          "Override 'Base Power'": null, // string, override text for 'Base Power'
          "Override 'Coin Power'": null, // string, override text for 'Coin Power'
          "Override 'Base Level'": null  // string, override text for 'Base Level'
        },

        "Upties": { // Dictionary, by default is null
          // Values of each uptie is cascade. If you set any value on uptie, it will remain on the next upties or until it is overwritten in another

          "-1": {   // Keys possible values: "1" | "2" | "3" | "4"

            "Icon ID": null,  // string, explained above
            
            "Affinity": null, // string, explained above, Affinity of skill on cetrain uptie level (Some guard skills can gain affinity on uptie 3/4)
            
            "Base Power": null, // int, Base Power from uptie
            "Coin Power": null  // int, Base Power from uptie

          }
        }
      }
    ]
  }
  ```
  To summarize main moments:
    - `ID` or `Icon ID` refers the file from `⇲ Assets Directory\[⇲] Limbus Images\Skills\Icons` folder with png extension.
    - You can write `Coin Power`, `Base Power`, and `Affinity` in Upties dictionary OR not attach the Upties at skill info and set them in `Characteristics` and `Specific` sections respectively (They will not be taken from these sections if Upties are attached to the skill info).
    - By changing cetrain Attributes you can create custom skills preview info (But it needs to move desc to the correct position under the skill name replication). ((I mean `Hide 'anything that can be hidden': true` and `"Show Affinity Icon": true`, it make skill name repliaction similar with that ones from official identity previews))