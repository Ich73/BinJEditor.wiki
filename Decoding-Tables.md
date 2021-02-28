## Introduction

Decoding tables are used to decode the binary data of a `.binJ` or `.e` file.  
  
BinJ Editor comes with two decoding tables:
  * [`DQM2-00040000000cf500.txt`](https://github.com/Ich73/BinJEditor/blob/master/Table/DQM2-00040000000cf500.txt) for _Dragon Quest Monsters 2: Cobi and Tara's Marvelous Mysterious Key_
  * [`DQMT-0004000000074600.txt`](https://github.com/Ich73/BinJEditor/blob/master/Table/DQMT-0004000000074600.txt) for _Dragon Quest Monsters: Terry's Wonderland 3D_
  
If you find any mistakes in those tables or want to add a table for another game, let me know by creating an [Issue](https://github.com/Ich73/BinJEditor/issues) or [Pull Request](https://github.com/Ich73/BinJEditor/pulls).


## Basic Structure
A decoding table is a simple `.txt` text file. Every line defines how to convert a binary value to a unicode character or is a comment. The different types are shown in the following table.

| Format | Description | Examples |
| --- | --- | --- |
| `<bytes>;<char>` | Decode every `<bytes>` with the character `<char>`. <br> The bytes are given as a hex value. | `0D;A`<br>`46;È`<br>`E01B;ジ`<br>`E11F;⇒` |
| `<bytes>;(<char>)` | Only use this conversion when _reading_ bytes to text, not the other way around. <br> This should be used for duplicate encodings of the same character. | `DE;(1)`<br>`E04E;(=)` |
| `<bytes>;[<name>]` | The character is a special symbol. <br> The text can be any arbitrary name for the character. | `E315;[LF]`<br>`E20D;[SlimeSymbol]`<br>`E308;[#08]` |
| `#<comment>` | The line is a comment and is not processed by the parser. | `# a-z` |
| ` ` | Blank lines are possible as well. | ` ` | 


## Special Symbols
### Control Codes
| Special Symbol | Description |
| --- | --- |
| `[LF]` | linebreak/newline |
| `[MSG3]`<br>`[MSG7]`<br>`[MSG8]` | indicates the speaker of a dialog |
| `[CONT]` | shows a little arrow indicating that the dialog continues when pressing a button |
| `[YesNoOption]` | shows `Yes` and `No` options to the player |
| `[Grey]`<br>`[Yellow]`<br>`[Red]`<br>`[Green]`<br>`[Brown]`<br>`[Blue]`<br>`[Pink]` | indicates the start of a colored text |
| `[Color]` | indicates the end of a colored text |
| `[CENTERED]` | centers the current line horizontally |
| `[GIRL]`<br>`[BOY]` | used to define different texts for playing as a girl or boy |

### Icon Codes
| Special Symbol | Description |
| --- | --- |
| `[...]` | horizontal ellipsis `…` |
| `[SlimeSymbol]` | symbol for the slime family |
| `[DragonSymbol]` | symbol for the dragon family |
| `[NatureSymbol]` | symbol for the nature family |
| `[BeastSymbol]` | symbol for the beast family |
| `[MaterialSymbol]` | symbol for the material family |
| `[DevilSymbol]` | symbol for the devil family |
| `[ZombieSymbol]` | symbol for the zombie family |
| `[???Symbol]` | symbol for the ??? family |
| `[BrownFist]` | symbol for physical abilities |
| `[Lightning]` | symbol for spell abilities |
| `[GreenPlus]` | symbol for healing abilities |
| `[ThreePlus]` | symbol for stat-boost abilities |
| `[SwordSymbol]` | symbol for swords |
| `[SpearSymbol]` | symbol for spears |
| `[WhipSymbol]` | symbol for whips |
| `[ClawSymbol]` | symbol for claws |
| `[StaffSymbol]` | symbol for staffs |
| `[AxeSymbol]` | symbol for axes |
| `[HammerSymbol]` | symbol for hammers |
| `[YellowItem]` | symbol for usable items |
| `[BrownChest]` | symbol for precious items |
| `[GoldenBlock]` | symbol for materials |
| `[SilverBlock]` | symbol for materials |
| `[BronzeBlock]` | symbol for materials |
| `[PurpleBlock]` | symbol for materials |
| `[GoldenKey]` | symbol for golden keys |
| `[SilverKey]` | symbol for silver keys |
| `[BronzeKey]` | symbol for bronzen keys |
| `[WhiteKey]` | symbol for white keys |
| `[GreenKey]` | symbol for green keys |
| `[BlueKey]` | symbol for blue keys |
| `[RedKey]` | symbol for red keys |
| `[PurpleKey]` | symbol for purple keys |
| `[GoldenBadge]` | symbol for golden titles |
| `[SilverBadge]` | symbol for silver titles |
| `[BronzeBadge]` | symbol for bronzen titles |
| `[RankF]` | symbol for rank F |
| `[RankE]` | symbol for rank E |
| `[RankD]` | symbol for rank D |
| `[RankC]` | symbol for rank C |
| `[RankB]` | symbol for rank B |
| `[RankA]` | symbol for rank A |
| `[RankS]` | symbol for rank S |
| `[RankSS]` | symbol for rank SS |
| `[StandardSizeSymbol]` | symbol for standard size monsters |
| `[PowerfulSizeSymbol]` | symbol for powerful size monsters |
| `[HugeSizeSymbol]` | symbol for huge size monsters |
| `[GiganticSizeSymbol]` | symbol for gigantic size monsters |
| `[GrayStar]` | symbol for no rank offset |
| `[1/4-Star]` | symbol for +25 rank offset |
| `[2/4-Star]` | symbol for +50 rank offset |
| `[4/4-Star]` | symbol for +★ rank offset |
| `[MoneySymbol]` | symbol for money |
| `[MaleSymbol]` | symbol for male monsters |
| `[FemaleSymbol]` | symbol for female monsters |
| `[MaleAndFemaleSymbol]` | symbol for male/female monsters |
| `[PartySymbol]` | white flag on red background, symbol for the party |
| `[StandbyPartySymbol]` | white left-right arrow on blue background, symbol for standby party |
| `[MonsterFarmSymbol]` | white right-down arrow on green background, symbol for monster farm |
| `[SmallPartySymbol]` | white flag on red background, symbol for the party |
| `[SmallStandbyPartySymbol]` | white left-right arrow on blue background, symbol for standby party |
| `[SmallMonsterFarmSymbol]` | white right-down arrow on green background, symbol for monster farm |
| `[NeverAI]` | cross on red background, symbol for never usage |
| `[OftenAI]` | circles on green background, symbol for often usage |
| `[AsNeededAI]` | cirlce on blue backgorund, symbol for as needed usage |
| `[BigStar]` | big star, used for animations |
| `[FlippedBigStar]` | flipped star, used for animations |
| `[H]` | small H |
| `[P]` | small P |
| `[M]` | small M |
| `[Lv]` | small Lv |
| `[StarSymbol]` |  |
| `[UncheckedCheckbox]` | unchecked checkbox, used in menus |
| `[CheckedCheckbox]` | checked checkbox, used in menus |
| `[BluePlus]` |  |
| `[QuestionMark]` |  |
| `[WhiteRightArrow]` | white right arrow `▷` used for dialog boxes |
| `[BlackRightArrow]` | black right arrow `▶` used for dialog boxes |
| `[WhiteDownArrow]` | white down arrow `▽` |
| `[BlackDownArrow]` | black down arrow `▼` |
| `[GreenUpArrow]` | green up arrow |
| `[RedDownArrow]` | red down arrow |
| `[TopToRightArrow]` |  |
| `[YellowRightArrow]` |  |
