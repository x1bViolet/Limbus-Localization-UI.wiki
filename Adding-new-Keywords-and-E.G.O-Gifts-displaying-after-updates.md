# Keywords
To make keywords properly highlightable on preview by [KeywordID] after their adding to game, these actions need to be done:
- Make sure you translated them in your `Bufs*.json` files, and folder with these files **is** your `Keywords Directory` that defined in `⇲ Assets Directory\Configurazione^.json` for your custom language properties that you selected (Otherwise their name will be selected from fallback keywords directory files).
  - Example with Fell Bullet effect for recent Yi Sang Identity:

    <img width="1064" height="232" alt="Screenshot 2025-07-11 231535" src="https://github.com/user-attachments/assets/c931c16f-77fe-4003-b765-b4c455295600" />

    <img width="1114" height="242" alt="Screenshot 2025-07-11 231726" src="https://github.com/user-attachments/assets/7f7fca68-36eb-479e-b03e-edf39bef133e" />

- Download keyword `.png` image from [Wiki.gg Status Effects images category](https://limbuscompany.wiki.gg/wiki/Category:Status_Effects?fileuntil=Ammo+-+Atelier+Logic.png#mw-category-media) (Several pages of icons by alphabet) or [Organized Assets Drive](https://drive.google.com/drive/folders/1aotss7B1off9MUphMuBDdrK9rfVRf6y0) (Sort by change date) after some time, when they are uploaded to these resources.
  - Wiki:

    <img width="940" height="480" src="https://github.com/user-attachments/assets/5d7d2c5c-b792-4443-a85e-f3e46042cd33" />
    <img width="940" height="480" src="https://github.com/user-attachments/assets/73892d9d-97f9-4ba9-b473-434ed49b0cc9" />
- Move image to the `⇲ Assets Directory\[⇲] Limbus Images\Keywords` directory at program location.
- **<u>Rename</u>** image to keyword ID.

  <img width="535" height="236" alt="image" src="https://github.com/user-attachments/assets/8a875b3d-82a4-4e70-87d5-2a058f648624" />

- Define a color for it in `⇲ Assets Directory\[+] Keywords\Keyword Colors.T[-]` as well (Just .txt file), by default color is always brown as for neutral status effects (Same need to be done for new Skill Tags from `SkillTag.json` in `⇲ Assets Directory\[+] Keywords\SkillTag Colors.T[-]` file, by default color for them is green).
  - File text and formatting:

    <img width="463" height="548" alt="image" src="https://github.com/user-attachments/assets/3beb949f-cb6f-44fe-ba39-755ad4140e8a" />
----
# E.G.O Gifts
- Download E.G.O Gift `.png` image from [Wiki.gg E.G.O Gifts images category](https://limbuscompany.wiki.gg/wiki/Category:E.G.O_Gifts) or [Organized Assets Drive](https://drive.google.com/drive/folders/12heHre-0ZS8UtpZW7v1SVJqL1MnlnMrU).
  - Wiki:
    
    <img width="940" height="580" alt="image" src="https://github.com/user-attachments/assets/2b1a7db1-7227-4520-ab63-00207d9283d0" />

- Move image to the `⇲ Assets Directory\[⇲] Limbus Images\E.G.O Gifts`.
- Open `⇲ Assets Directory\[⇲] Limbus Images\E.G.O Gifts\⇲ Display Info.json` file and add definition for E.G.O Gift according to its ID.
  - Important note: if E.G.O Gift has several upgrade levels with different IDs (E.g. 9001 first, 19001 with 29001 for '+' and '++' respectively), add single definition by first (9001) ID, the other two ('+' and '++') will be recognized and associated with it automatically.
  - Example E.G.O Gift definition:

    <img width="741" height="309" alt="image" src="https://github.com/user-attachments/assets/04bc2405-7723-4bf2-b04e-27549d22a029" />

  - As `"Image"` set downloaded image name, image file must be inside `⇲ Assets Directory\[⇲] Limbus Images\E.G.O Gifts` directory.
  - Specify `"Affinity"`, `"Keyword"`, and `"Tier"` to make it display correctly:
    - `Affinity` possible values: `Wrath` / `Lust` / `Sloth` / `Gluttony` / `Gloom` / `Pride` / `Envy`
    - `Keyword` possible values: `-` / `Burn` / `Bleed` / `Poise` / `Tremor` / `Charge` / `Rupture` / `Sinking` / `Blunt` / `Slash` / `Pierce` / `Or any keyword ID`
    - `Tier` possible values: `-` / `1` / `2` / `3` / `4` / `5` / `EX`