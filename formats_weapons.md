# weapons

`res/weapons.txt` is a Tab Separated Values file. Blank lines and lines whose first character is a `#` are ignored. Each remaining line represents one weapon.

## Fields

Each weapon has the following fields, specified in this order in the file

### Name

Represents the name of the weapon. This is both the user-displayed name for the item, and the identifier used in e.g. team saves to reference this item. The string may be free-form, but it may not fit in the UI if the name is too long.

NOTE: The game currently ignores weapons whose name includes "Debug", although this feature should probably be replaced with something like the proposed Category field

### Type

The weapon type. Determines which classes are allowed to use the weapon.

Also, the game treats Staves completely differently from other weapons.

May be one of: `Sword`, `Lance`, `Axe`, `Bow`, `Crossbow`, `Light`, `Anima`, `Dark`, `Staff`

NOTE: It may be worthwhile to make this enumeration extensible somehow; doing so may allow removing the Pref field

### Range

Represents the distance from an opponent that the user may attack from.

May be one of:

* The string `1-Mag/2` - representing a weapon whose minimum range is 1 and whose maximum range is half of the user's mag
* A string with two numbers separated by a hyphen-minus - e.g. `2-3` - representing a weapon whose minimum range is the first number and whose maximum range is the second number
* A string with one number - e.g. `1` - representing a weapon whose maximum and minimum range is the same number.

### Mt

The weapon's base might.

### Hit

The weapon's base hit

### Crit

The weapon's base crit

NOTE: A weapon which is not allowed to critical currently has a "Crit" of `-900`. It may make sense to have a special value `-` which actually disables criticals, instead of a hack value which is almost certain to not result in a critical.

### Uses

The number of times the weapon may be used before it breaks

### Worth

The price of items in the shop.

Note: Any items with 1 or `-` worth do not appear in the shop, although this feature should probably be replaced with something like the proposed Category field

### Effect

Which effectiveness class this weapon deals effective damage against.

May be one of: `-`, `Armor`, `Mount`, `Flier`

No units are part of the `-` effectiveness class. `Armor` represents units wearing armor. `Mount` represents units riding horses. `Flier` represents units riding Pegasi.

The effectiveness damage is 3 times mt, except in the case of Sol Katti whose effective damage is 2 times mt.

A proposed extension is to change the format to an effectiveness class followed by a space (U+20) followed by a number, e.g. `Armor 2`, where the effectiveness class is the same, and the number is the damage multiplier. If the number is missing, it defaults to 3. This is to replace the hard-coding of Sol Katti's effectiveness.

### Pref

The name of the only unit allowed to use this weapon.

If this is not `-`, this will not appear in the shop, and cannot be sold.

Additionally, the weapon should appear in that unit's inventory initially, but that is not controlled by this file.

### Mod

Represents a stat modifier granted by the weapon. Consists of a stat name, a space, and a number. (`([A-Za-z]+)\u0020(-?\d+)`)

The statistic may be one of: `Str`, `Def`, `Mag`, `Res`, `Skl`, `Spd`, `Lck`

The statictics of `HP`, `Mov`, `Con` and `Aid` may have effects, but are not specifically supported.

## Proposed Additions

### Trigger

Represents the Combat Trigger associated with this weapon. These are (as of v1.7.0) hardcoded.

Values are probably hardcoded (unless we want to deliver executable code over the network, which we probably don't)

Either names referencing FE (`Reaver`, `Brave`, `Crossbow`, `Luna`, `Nosferatu`, `Eclipse6`) or names describing the effects (`ReverseTriangle`, `StrikeTwice`, `IgnoreStrMag`, `PierceDefRes`, `HpDrain`, `HpToOne`, `HpToHalf`)

### Category

Represents a group of related items in which a team may have a limited number of. Can be an arbitrary string. Weapons
are in the same category if their Category fields are equivalent.

Possible use is that a ruleset may specify a limited stock of an inventory. For example, if the ruleset specified one
"Legendary" weapon per team, a team may not have more than one item with the "Legendary" category

E.g. Brave, HighCrit, Legendary, Effective, Unbuyable

### Icon

Currently, a weapon's icon is determined by indexing into `res\gui\gui_weaponIcon.png`. If weapons become moddable, there will probably need to be some other way to associate icons with weapons.
