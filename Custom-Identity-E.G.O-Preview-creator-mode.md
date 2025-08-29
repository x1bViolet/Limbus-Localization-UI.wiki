# Setup localization

To begin with, you need to create several localization files and a special Skills Display Info file to customize the display of skills.
---

> Notice: starting from 1.2:0 program version you can manually specify localization file type via special string property inside json after or before `dataList`. This eliminates the need to start the file name with 'Skills', 'Passive' or 'BattleKeywords' to match editor mode, so you can choose any names for these files: 
<img alt="image" src="https://github.com/user-attachments/assets/519bda51-9874-49b9-894c-b5c56032c00e" />

- String variants: `Skills` | `Passives` | `Keywords` (-> BattleKeywords mode) | `Keywords (Bufs)` | `Keywords (BattleKeywords)` | `E.G.O Gifts`

---
1. Keywords

    First of all it is worth starting with keywords, I recommend to create a folder somewhere and put there files starting with the line "Bufs" into which you have added temporary keywords for previews, this directory will be loaded over custom language on startup (Read further about `Additional Keywords Directory` to know how to use it):
    <img alt="Untitled" src="https://github.com/user-attachments/assets/08d206fc-8baf-48c6-a9f8-ef199915c074" />
    - To not touch `⇲ Assets Directory\[+] Keywords\Keyword Colors.T[-]` file to manually add colors for keywords, you just can add them inside json file itself for to each keyword (If the keyword is neutral, you may not write the color and then the default color will be brown (#9f6a3a)). This color will be taken for editor and keyword name display in new mode.
    - Once you done with keywords file, set directory with this file as `Additional Keywords Directory` in `Configurazione^.json` program's settings file:
      <img alt="Untitled 2" src="https://github.com/user-attachments/assets/cda22ccc-6604-4c5a-9e5b-0286b39646c4" />
      - You can also add a custom `SkillTag.json` file with same colors attaching scheme if you want to match the official images:

        <img alt="image" src="https://github.com/user-attachments/assets/9243021d-dbba-4385-8348-137f45289c3f" />

    - You can also optionally place the cut keyword pictures in the folder `⇲ Assets Directory\[⇲] Limbus Images\Keywords` (Any subfolders in it are also taken into account), this will display keywords icons from the custom Bufs file shown above in the editor text if you want to (Requires compliance with the file name and keyword ID of the same file, the file format should be png).

      <img alt="image" src="https://github.com/user-attachments/assets/a4cfca0c-fd9f-4f8f-9169-8c49163f835c" />

    `Additional Keywords Directory` overwrites your custom and fallback localization values.

2. Passives

    It doesn't have any special requirements, it's just passives file

    <img alt="image" src="https://github.com/user-attachments/assets/b5a0c790-5083-45a1-b9be-a76564b47a0f" />

3. Skills

    Every skill must have only one uptie level with info (If there are many, only first will be readed as information).
    In skills after editing, I recommend adding the `Affinity` property to Uptie Level, as it will help you better navigate to drop-down lists when you select an ID from the localization and display information, coloring it into a corresponding sin:

    <img alt="image" src="https://github.com/user-attachments/assets/a2895d0f-9791-4c49-8b99-00fd08ddb349" /> <img alt="image" src="https://github.com/user-attachments/assets/f270f91e-b1b8-400d-97a5-f7d2b409a285" />

4. Skills Display Info

    The last step with files. These files have been added with the previous update so that the appearance of the skills can be written manually without game data files.

    There you can see example of skill definitions within file, another one is available in 'Template' that described at start of this wiki page:

    <img alt="image" src="https://github.com/user-attachments/assets/9f86d4d2-ebb8-4530-98e7-f723575a4d6b" />

    `(Name)` property will be shown in the drop-down list when choosing a skill constructor.

    Examples can be found in [1.2:0 Release](https://github.com/x1bViolet/Limbus-Localization-UI/releases/tag/LCLI1.2.0) withing [Project.Examples.Wu.Branch.Yi.Sang.and.You.Branch.Sinclair.7z](https://github.com/x1bViolet/Limbus-Localization-UI/releases/download/LCLI1.2.0/Project.Examples.Wu.Branch.Yi.Sang.and.You.Branch.Sinclair.7z) attached archive file attached. (`「Heishou Pack - Wu Branch Adept」 Yi Sang\Yi Sang  ❰Skills Display Info❱.json` and `「Heishou Pack - You Branch」 Sinclair\Sinclair  ❰Skills Display Info❱.json` in archive)

    Full guide about possibilities of Constructor files can be found on another wiki page: https://github.com/x1bViolet/Limbus-Localization-UI/wiki/Skill-names-replication.
    
    The only difference is that in this new mode, Base and Coin Power are disabled by default, as well as Atk Weight with Level number. It has only meaning that shows on this screenshot.


# Begin creating custom preview

Basic things:
- Names and texts font match the selected custom localization properties.
- <style> tag is disabled for skills.
- When switching to this mode, topmost window state is being disabled.
- Save current view as image can be done via button with canvas icon in title bar or Ctrl + P. File saving dialog will be shown instead of instant saving into `⇲ Assets Directory\[⇲] Scans`.
- To disable keywords underline and sprites, go to the settings and scroll down to the "Preview Scan" section and remove the checks from the corresponding two options 'Display [KeywordID] Sprites/Underline' (By the specific of program, it applies only to the last updated text element with Limbus text, so I advise you to press the 'Refresh text' button in the context menu for added text items or reload the project to completely update all text fields). All other settings from there do not matter except the Scale Factor, I advise you not to change it as it causes disproportionate image weight increase.

Files attaching.
- All selected files that are in the same (Or sub-folder) together with the saved (Save it first somewhere before attaching images or files) project file are marked as relative through ":Project:" in path to indicate the full path to the project json file, maybe that allows to share it without without having to re-select all files:
  <img alt="Untitled 3" src="https://github.com/user-attachments/assets/4f9077c7-f63f-4550-b032-bfd21e2feb3b" />

Switching into new mode and back to regular editor (No progress loss until you quit the program):
<img alt="image" src="https://github.com/user-attachments/assets/8b6af52a-0e8d-4c0a-aa28-5105bcb83a19" />

Editor overview:
<img alt="image" src="https://github.com/user-attachments/assets/9b07cdb3-3057-4577-abf0-9c2af82465a8" />
You can collapse or expand sections by clicking on their headers.

## Adding text items:

1. In 'Text info sources' section select all files you created in previous steps:

    <img alt="image" src="https://github.com/user-attachments/assets/31519774-a01f-4230-8a4c-2d357276cb09" />

2. After you added text item to column (And it was automatically focused), select corresponding IDs from loaded files:

    <img alt="Untitled 4" src="https://github.com/user-attachments/assets/998afac6-c9b8-44dd-8abe-f6b39c7e8a75" />

    > Focus on the text items by left-clicking on them.

3. If all neccessary IDs was selected, you will see it (For skills you need to select constructor and localization id both, only then skill will be shown):

    <img alt="image" src="https://github.com/user-attachments/assets/609a21a1-a93a-4171-ba48-0b6005682d0d" />

---
Change all other settings at your own discretion and don't forget to save your project.

Advices:
- For more precise adjustment through the sliders you can clamp the right or left part of the line and Thumb will start to shift to the side at 1px speed.
- `Ctrl` + `F` to hide/show "[Column №1/2] Add item.." buttons.
- Left-clicking on a section header collapses/expands it.
- Saving current view as image still done via the button with the Canvas icon in the title bar.
- This editor mode is different from the others, that is, you can switch to it at any time via the button shown above and go back without losing changes (For example, back to editing some skill or keyword).
- If you creating E.G.O skill view (Change portrait type at 'Image parameters section'), change 'Text background fadeout softness' to zero and increase 'Allocated width for portrait'.
- When you want to trim Skill icons from the official image, they should fit well with this approach (I repeat, the Skill icons are selected at the moment of creating the Display Info file via the "Icon ID" property):
    <img alt="image" src="https://github.com/user-attachments/assets/aa1cdeba-4c23-47ad-ac0b-9ff92cc49fe8" />
