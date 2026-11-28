# Clone Pack Tools

Tools for building a Dionysus pack: fighters, items, stages, menus, Mii
hats and outfits, enemies, and spirits with their DLC spirit boards.

* **Clone Pack Workbench**, a window that does all of it.
* `make_clone_pack.py` writes the `config.json` for a fighter or item clone.
* `lint_clone_pack.py` checks a fighter or item pack.
* `lint_stage_pack.py` checks a stage pack and writes its `config.json`.
* `lint_menu_pack.py` checks a menu pack against every pack installed beside it.
* `lint_mii_pack.py` checks a Mii parts pack and writes its `config.json`.
* `lint_enemy_pack.py` checks an enemy pack and writes its `config.json`.
* `lint_spirit_pack.py` checks a spirit pack's `spirit/` prcxml files (spirits and boards), pictures and names.

Needs Python 3.8 or newer. Works from wherever you unzip it.

## Starting

Double click `Clone Pack Workbench.cmd`, or run `python clone_pack_gui`. Open
your pack folder: the window reads what is there and fills itself in. Nothing
is written until you press a button, and every button prints the command it
ran. The **Help** tab (or F1) opens this guide.

- **Working on** picks the kind you are editing: fighter, item, stage, menu,
  Mii, enemy or spirit.
  A `*` marks the kinds already on disk.
- **Part** picks which one, since a pack may hold several of a kind. **New
  part** starts another; **Remove part** forgets one without touching its
  files.
- **Add this part to the pack** creates its folders and manifest.
- **Theme**: System follows Windows' app mode, also while the window is open;
  Light or Dark fixes it. Kept for your user in
  `%APPDATA%\Clone Pack Workbench\settings.json`.

Rules and settings no manifest can hold go in `clone_pack_gui.json` inside the
pack. The game never reads it.

Before the window writes over any file in the pack, it copies the old one to
`backups/<pack>/<date and time>/` beside the tools, keeping its path. The
**Backups** button opens that folder. Nothing in the pack is ever deleted.

The window opens no larger than the screen and works down to 720x480: a form
taller than the window scrolls, hints wrap, and the divider above **Output**
drags.

## Two ways to register

A pack with a plugin registers from code: the **Rust** tab writes a `lib.rs`
whose `main` builds a `Manifest` (or `ItemManifest`) from the other tabs and
calls `register`. A pack with no plugin registers from `fighter.toml`,
`item.toml` or `stage.toml`, which the **Identity** tab writes. Both carry the
same keys; if a pack has both, the engine reads the file first and the
manifest returns that kind. A menu pack registers from `menu.toml` alone; its
plugin, when it has one, answers its Lua and sets battles up. A Mii pack is
`mii.toml` and its files, with no plugin; so is a spirit pack, with its
`spirit/` prcxml files.

A pack made from a one-slot mod keeps its plugin: tick **Plugin keeps its CSK
and ParamConfig code**. Then:

- the manifest says `own_css()` (in the file, `css = false`);
- the plugin's `add_chara_db_entry_info` publishes the select entry and its
  `param_config::update_*` calls set the `vl.prc` values, with the clone's
  names in place of the base's; the Rust tab writes both calls;
- the select row copies the base's (`clone_from_ui_chara_id`) and sets every
  value with `Overwrite`: World of Light lists only copied rows, and on a
  copied row CSK keeps the base's value over an `Optional` one.

## The tabs

### Identity

The base, names, costumes (any number; ones the pack has no files for reuse
its lowest) and articles (listed from the folder; click one, pick its source
fighter and weapon, Add). The **Write** buttons write `config.json` and the
manifest, keeping lines you added by hand: the flat keys, `[kirby]`,
`[params]` and any `[[kirby.motion]]` or `[[kirby.mesh]]` table you wrote.

Each table panel reads back what the file holds. Add checks a row with the
engine's rules and replaces the row with the same name (or status, or article
and vertex); click a row to change it.

For a fighter:

- **Articles**: a Kirby copy article's files go in
  `fighter/kirby/model/<name>/c00` and `fighter/kirby/motion/<name>/c00`. The
  generator lists them in `fighter/<clone>/kirbycopy/cNN` and fills every other
  costume from what you ship; without files the engine skips the article unless
  its source fighter is in the match. A **Platform (.lvd)** file in the article's model folder
  makes it a platform (`lvd`). Untick **run the source's scripts** for an article
  written for Smashline's `use_original_code = false`: only your scripts run, and it
  needs its own model and `motion_list.bin` (`original_code`). **show the source's
  weapon kind** follows it unless you set it apart (`original_kind`). **Article hurtboxes** and **Article platform
  vertices** list each article's `[[article.hurtbox]]` and
  `[[article.lvd_vertex]]` tables.
- **Switches with**: the one or two other clones sharing the player slot
  (`switch`).
- **Partner**: blank for the base's default, `none`, `copy` or another
  clone's name (`partner`).
- **Command inputs**: the game's own commands (`[commands] vanilla`), their
  tuning and the clone's own `[[command]]`s. Click one to change it; Add
  replaces the one of that name. Build an input on the stick: each click adds
  the direction under the pointer, the middle is neutral, right click or
  Undo takes the last one off. Its zones follow the stick ranges and the
  neutral threshold. **Faces the opponent** turns the fighter toward its
  opponent in a 1-on-1.
- **Float**: Peach's float, written into the plugin. Blank fields keep her
  values; **Throws mid-float** is the held item down special throws (her
  turnip is `peachdaikon`). Saved in `clone_pack_gui.json`, since
  `fighter.toml` has no float. A Peach or Daisy clone floats already.
- **Glide**: Brawl's glide with Meta Knight's, Pit's or Charizard's values,
  written into the plugin and saved in `clone_pack_gui.json`. It starts from
  the float's input, so ticking one clears the other.
- **Item hand**: the hand the fighter holds, throws and swings items in
  (`item_hand`): the base's, left (`HaveL`) or right (`HaveR`). It says which
  hand the base uses and lists each bone the engine changes: held items, the
  second grip, the other hand some bases name (Link, Toon Link, Hero, Byleth,
  Steve) and the hitboxes of swung items (`commonhave`). A base that holds
  items in its mouth takes the hand picked; Ivysaur, with no hand bones, is
  refused.
- **Tether**: a donor's air tether and ledge grab (`[tether]`) and ledge
  boxes of your own (`[[tether.box]]`). It names the donor articles to mint.
- **CPU**: **CPU AI** (`cpu_ai`) gives the CPU
  another fighter's AI; blank keeps the base's. That fighter's AI code and AI
  files load with yours. The clone's own attack list and data are under
  **Parameters > prcxml files**. **CPU special sets** pair a condition (a
  lowercase Rust name, as `sword_drawn`) with the set (rows 22 to 45) each
  special comes from while it is true. The Rust tab declares each condition
  `false` for your check; the first true one picks the sets.
- **HUD**: a borrowed HUD or the pack's own layout (`[hud]`).
- **Move list pages** and **Picture pages**: `[move_list]`, extra move list
  pages past the game's four, and the ones that show a picture.
- **Grab rules**, **Motions on every fighter** and **Partner follow
  params**: `[[grab]]`, `[[global_motion]]` and `[partner_params]`. A grab's
  status or **Then** can be `own N`, your fighter's own status N.
- **Kirby copy motions** and **Kirby hat pieces**: `[[kirby.motion]]` and
  `[[kirby.mesh]]`. **Extra copy model** is `model` in `[kirby]`. A copy
  motion keeps the keys it has no column for.
- **Make Final Smash folders** makes `finalsmash/<name>/shared/` and
  `prebuilt;/movie/fighter/<name>/c00`; **Write config.json** declares what
  you put there, and the Rust tab shows the calls that start them.

For a stage, every `stage.toml` key, and:

- **Moving platform sets** (`dynamic_collisions`) and **Paused motions**
  (`paused_motions`).
- **Secret place**: picking another stage while holding L, R or both plays
  this one instead, like Boxing Ring's Punch-Out!! version (`secret_of`,
  `secret_command`). Blank removes both lines; a Grid position of -1 leaves
  the stage no icon of its own.
- **Normal form loads** `battle` (`normal_tree`): a stage made only as a
  battle form plays its battle tree in every form, Normal included. Opening
  a pack with only a battle tree sets it. Blank removes the line. The Normal
  form still runs the behaviour donor's Normal-form code, so pick a donor
  without Normal-form gimmicks (such as `battlefield` or `end`) and set the
  stage your files come from as **Content donor**. The donor's Normal-form
  `.stdat` is added to the battle tree under its own name.
- **Hazards** `off` or `on` (`hazards`): the donor's hazards stay off, or on,
  whatever the Stage Hazards rule says. Blank follows the rule and removes the
  line.
- **Items start from**, **Items left out** and **Items let back in**
  (`items_start`, `items_off`, `items_on`): the items, Assist Trophies and
  Poké Ball Pokémon the stage leaves out, starting from the donor's list or
  from all. **Pick items** ticks every one by its English name; ticked can
  appear. Blank removes the lines.
- **Ladders**, **Barrel cannons**, **Springs** and **Doors**, written after
  the stage's keys. A table you did not change keeps its lines and comments.

For an item:

- **Base item** lists Assist Trophies, Pokemon and bosses too.
- **Family members**: every member's resource name in the base family's
  order, this item first, written to `item.toml` as `members`. **Fill
  family** writes them from the base: Galleom's family is Galleom, its
  missile and its shockwave, so a clone named `boss` gets `boss`,
  `boss_missile` and `boss_shockwave`.
- Each member loads its own files from the top folder its base lives in:
  `assist/<member>/`, `pokemon/<member>/`, `boss/<member>/` or
  `item/<member>/`.

For a menu:

- **Script folder**: `ui/script/menu/<this>/`.
- **Modes**, **Sequences** (`[[sequence]]`), **Layouts**, **Preloads** and
  **Script patches**: a table each. **Write menu.toml** rewrites them,
  keeping only the comments above the first.
- **Galleries** and **Gallery items** (`[[gallery]]`, `[[gallery_item]]`):
  pages of 3D models on the modes page (`docs/wiki/MENUS.md`, Galleries). A
  gallery has an id, a name, a description, an order and music (song ids from
  the CSK music databases in this pack and the packs beside it). An item is a
  fighter, a clone of this pack or a vanilla one, in a costume, with a name,
  a text, a group and sources; `\n` starts a new line. Items show in the
  order listed: **Move up** and **Move down** reorder them. A grid skin is a
  layout with `scene = "gallery"`.
- **Runs as** is one of the game's modes by name: `melee_normal` (Smash),
  `other_training` (Training) and the rest in the engine's
  `docs/wiki/MENUS.md`. A sequence needs only an **Id**; the engine picks
  its code.
- **Compile Lua** builds the `.lua` files in **Lua sources** (keep them
  outside the pack) into `ui/script/menu/<folder>/` with **SSBU luac**, or
  `SSBU_LUAC` when blank.
- **Ready-made mode** writes a mode's Lua into **Lua sources** and its row
  into **Modes**, with no plugin: `duel` (your fighter against a CPU,
  straight into the battle), `pick` (the players pick fighters, then fight on
  **Stage**), `boss` (the game's boss battle against **Boss**, a boss clone's
  name included) or `movie` (a `stream:/movie/...` WebM full screen). A
  Mii Fighter is refused in `duel` and `boss`: only the select screen gives
  it a Mii, so use `pick`.

For an enemy:

- **Name** and **Base enemy** go in `enemy.toml`; the engine clones it at
  boot.
- The other fields are for the Rust tab's plugin: when the enemy comes out,
  where, how long it stays, and Nabbit's walk speed. Off its home stage only
  Flying Man fights by itself, so a Nabbit clone gets the Rust tab's walk.
- **Write config.json** lists `enemy/<name>/` and `effect/enemy/<name>/`
  from what the pack ships. **Fix motion list** makes `motion_list.bin` name
  the enemy's own folder, or it plays the base's animations.

For Mii hats and outfits:

- **Hats** and **Outfits**: a table each. **Base** is the game's hat or outfit
  whose row the part copies; the other columns change that copy.
- **Write mii.toml** rewrites them. **Write folders to config.json** lists
  each part's folders and files from what the pack ships.

For spirits and DLC spirit boards, kept in the pack's four `spirit/` prcxml
files:

- **Spirits** lists the pack's spirits. Type an **Id**, pick a **Base
  spirit** (the game's or one of the pack's) and a **Name**, then **Add a
  spirit**: every row of the base (its row, its battle and fighters, its art
  placement) is copied into the files under the new id, ready to change.
  **Remove** takes the clicked spirit out; its pictures and name stay.
  **Set name** writes the name to `ui/message/msg_spirits.xmsbt` as
  `spi_<id>`, beside the entries already there.
- **Copy pictures** copies `.bntx` files to
  `ui/replace/spirits/spirits_N/spirits_N_<id>.bntx`, each by the size its
  file or texture name says (`spirits_0_` to `spirits_3_`). The list shows the
  sizes each spirit has.
- **Import from Spirit Board** reads the export of
  [Spirit Board](https://gamebanana.com/tools/9621), made by Tougon and redistributed by Hinata (its
  `ArcOutput` folder, or the app's own folder). Every spirit the game does not
  have becomes a copy of the game spirit it is closest to with the export's
  values on top, with its name and pictures. The pack then works beside every
  other spirit pack, where the export's own tables replace the game's whole.
  Changes the export makes to the game's own spirits are listed, not
  imported: Dionysus adds spirits and changes none of the game's.
- **DLC spirit boards** lists the pack's boards. **Add a board** copies the
  base board's row (prize, music, background number) under the new id, with
  the **Name** and **Spirits** typed (ids, the game's or this pack's,
  separated by commas); **Set name and spirits** changes the clicked board's.
- **Make board art from pictures** asks for a button banner and a card picture
  and writes `ui/layout/menu/dionysus_boards/spb_<id>/layout.arc` (banner 462 x
  92, card 460 x 796, each cropped to its shape), then sets the board's `art`.
  The pictures show in place of the board's name, so put its title in them.
- **Make a background from a picture** writes the board's own background
  layout at a number from 11 that neither this pack nor a pack beside it
  ships, then sets its `layout_no`.
- Pictures are PNG; with Pillow installed (`pip install pillow`) any picture
  it reads, and faster.
- **Edit their values** opens **Parameters > prcxml files**, where every value
  of the four files is changed.
- A pack made with an older Workbench keeps its `spirit.toml` rows until the
  page first saves: they then move into the prcxml files, and `spirit.toml`
  keeps its comments only.

**Rename files** changes a part's name everywhere the pack carries it: type
the new name, click the button, check the two names.

- Every folder and file whose name holds the old one is renamed:
  `fighter/<old>/`, `ef_<old>.eff`, `vc_<old>_c00`, `chara_0_<old>_00`,
  Kirby's `copy_<old>`, `<old>body` animation folder and
  `vc_kirby_copy_<old>`.
- Files below a costume folder (`c00`, `c01`, ...) keep their names, since
  models and motion lists ask for them by name: textures, animations,
  `<old>.marker`. The paths that point at them keep those names too.
- Every line of `config.json`, the manifests, `msg_name.xmsbt` and the saved
  state that mentions it is edited, whole word only (`wawa` never touches
  `wawaman`).
- Files that hold the name inside their bytes (`plugin.nro`, `.eff`, `.bntx`,
  `.prc`, sound banks) are listed, not changed: rebuild the plugin with the
  new name, edit the others by hand.

**Renumber costumes** moves a fighter's costumes onto c00, c01, ... in the
order its body model ships them. The select screen the engine publishes
starts at c00, so a pack at c120 to c127 asks for folders that do not exist
and the match never finishes loading.

- Every folder and file that carries the costume moves: model, motion,
  camera, Kirby copy, `_cNN` sound banks, one-slot effects, trails, and the
  select screen pictures `chara_N_<name>_NN.bntx` (also under the ui_chara
  name).
- On a pack still under the base's own name, it offers to rename it to the
  Resource name first.
- What the form holds stays: type the name, series and the rest, then press it.
- The lowest one-slot effect is copied to `ef_<name>.eff`, the name the
  engine loads.
- `ui/param/database/ui_chara_db.prcxml` goes to Backups (it patches the
  base's own row).
- The manifest and the saved state drop their first costume. `config.json` is
  not touched: write it again.

### Files

What the folder ships against what `config.json` declares.

### Parameters

Two sub-tabs: **Rust / fighter.toml** (`item.toml` for an item) writes rules
the engine applies; **prcxml files** writes the files ARCropolis patches, and
a spirit pack's `spirit/` files.

#### Rust / fighter.toml

Pick a table, click a field, type a value, Add. Which syntax each table takes:

| Table | Syntax |
|---|---|
| a fighter's own `vl.prc` (`param_special_*`, ...) | ParamConfig: `param_config::update_*` on the Rust tab with the plugin flag, `WAWA.param(..)` after `register` or `[params]` without it |
| `fighter_param`, `param_motion`, `common`, `param_thrown` | engine: `WAWA.param(..)` after `register` or `[params]`; the game reads these past ParamConfig |
| an item's `item_common`, `item_owner_param` | `WAWA.common(..)` / `WAWA.owner_param(..)` after `register` or `[common]` / `[owner_params]`; label and name fields are Rust calls |
| an item's own `param.prc`, a stage | the files themselves |

Lists inside `vl.prc` (`hit_data`, ...) are not rules: ship your own
`vl.prc` under every costume.

#### prcxml files

The prcxml files the part can ship, each starting as a copy of the game's own
values (13.0.5). Those come with the Workbench, in `clone_pack_gui/data/params/`.

- Pick a file. The list says whether the pack has it and where it starts from.
  A row file (`fighter_param`, `fighter_param_motion`, the CPU row, an item's
  or enemy's common row, a stage's sound, box and item switches) starts from
  the base's or donor's row; `vl.prc` and an item's own `param.prc` start from
  the pack's own file when it ships one.
- Click a value, type the new one, **Set** (or Enter). Changed values are
  green; **Back to the game's value** undoes one, and takes out a key of your
  own.
- **Save** writes what you changed, in the shape Dionysus reads. **Write every
  value** writes the whole copy instead. The linter checks the file as it is
  saved.
- Dionysus sets the numbers under a group, or in a list's first row, of
  `vl.prc` and an item's `param.prc` itself. Change anything else there (a
  later row, a list inside a group, a hash40, text) and **Save** also writes
  the part's own copy of the base's file, then writes `config.json`, so
  ARCropolis patches that copy with your prcxml. The base keeps its own file.
- `vl.prc` and the item, enemy and stage params of their own take keys of your
  own: name one (`field` or `group.field`), pick its type, **Add**.
- A fighter also lists **CPU attack list** and **CPU attack data**
  (`fighter/<name>/ai/param/`), starting from the `cpu_ai` fighter's files,
  else the base's. Building `config.json` shares the one the pack does not
  ship and lists both in every costume group. Attack list rows show their
  slot and move (`[7] neutral special: special_n_start`, `[12] unused`,
  `[22] set 1 neutral special`); attack data rows show their move.
- A stage also lists its `stageparam_<place>.stprmxml` (camera, star KOs;
  Normal and Battlefield/Omega forms), the donor-named `.stdatxml`
  and `render/render_param.prcxml`, each starting from the donor's file.
  Dionysus patches the clone's borrowed file when the game reads it, so the
  share in `config.json` stays.
- A spirit pack lists its four `spirit/` files, holding the rows the Identity
  tab added. Every value can be changed; **Save** writes the whole file.

### Lint

Runs the checker and lists what it found. A spirit pack is also checked by
`lint_spirit_pack.py`.

### Optimize

**Scan** lists every costume file whose bytes equal a lower costume's twin
(models, textures, motions, cameras, sound banks, Kirby hats) with the size it
costs. **Apply** takes those copies out of the pack (each kept in backups) and
adds `share-to-added` lines to `config.json`, so the name still loads from the
lower costume's file. Run **Lint** afterwards.

- `.marker` files, manifests and the plugin are never touched.
- A name `config.json` already aliases is left as it is.
- Empty folders are dropped.

### Vtables

Every vtable entry the part can hook, with its address for the base and a
signature read off the game:

- a fighter: its own vtable, its agent's `L2CFighterCommon` entries, the
  entries Kirby runs while he holds its ability, and each article's weapon
  vtable and `L2CWeaponCommon`;
- an item: its own vtable and its agent's first ten entries;
- an enemy: its class vtable (77 entries, `CHANGE_STATUS` and
  `REQUEST_STATUS` named) and its copy of the enemy object vtable (163
  entries, `INITIALIZE`, `START`, `UPDATE_1` to `UPDATE_9` named).

Double-click an entry, or select several and **Hook selected**; each calls the
original on the Rust tab. The line under the table shows the whole entry under
the pointer, or else the selected one, and what it is written as:

- a fighter's own entries and its articles' weapon entries go through Smashline
  2.0: a function and its `replace_fighter_vtable` or `replace_weapon_vtable`
  line in `main`, calling `get_original_fighter_vtable` or
  `get_original_weapon_vtable`. Cargo.toml needs `smashline` at tag `v2.0.0`, and
  the player needs Smashline 2.0;
- the other tables have no Smashline call and become `#[hook]`.

**Costumes** limits the selected fighter entries to those slots (`4, 5`), through
`replace_fighter_vtable_costume`; leave it empty and **Set on selected** to lift
the limit. A costume any entry lists runs only the entries that list it.

The fighter, weapon and item tables are this clone's own copies, so a hook there
runs for it alone. An enemy has no `#[hook]`: each entry becomes a function
that calls `original_entry` (or `original_object_entry`) and a
`set_vtable_entry` (or `set_object_vtable_entry`) line in main. The base's
own enemies keep the game's entries. On a Nabbit clone, `CHANGE_STATUS` and
`REQUEST_STATUS` call the engine's routing to its driver.

The signature comes from every implementation of the entry in the game:

- a declared integer argument the function does not use is harmless;
- floats are `f64`, so an `f32` passes through unchanged;
- the return is `u64`, `f64` or, for common entries 10 and 12, `L2CValue`;
- an entry whose return could not be settled (some implementations return an
  integer, others a float, or it returns a struct) is listed but not offered,
  except two whose callers were read: the game ignores what they return.

Weapon entry 39 (`UNK39`) is the weapon's on-damage call, checked in a match:
it runs on every hit, pushes that deal no damage included, and `a2` is the hit
record (damage at `+0x04`, hit position at `+0x30`, attacker's object id at
`+0x44`). Fighter entry 68 is `ON_DAMAGE`. Addresses are main offsets for
13.0.4.

The fighter and weapon addresses, slot names and notes are incredibleplays'
[`smash-vtables`](https://github.com/theincredibleplayer/smash-vtables); the
notes on weapon entry 39 and fighter entry 68 are ours.

### Rust

One `lib.rs` for the pack, following the other tabs as you edit; copy it or
save it as `lib.rs`. Every argument carries a comment.

Per fighter:

- `fighter!`, a `<NAME>_COSTUMES` constant that drives the manifest, the CSK
  maps and the ParamConfig slots, and the `Manifest` and `register` in `main`,
  then one `WAWA.param("group.field")` call per value (`.set`, `.mul`, `.int`).
- The Smashline agents: the fighter, one per article and Kirby when the clone
  has copy statuses. An article's scripts and statuses go on
  `Agent::new("<fighter>_<article>")`, a Kirby copy article's on
  `Agent::new("kirby_<article>")`.
- A floating clone gets `float::register` and the float's agent; its two
  statuses are `own_status(0)` and `own_status(1)`, so yours start at
  `own_status(2)`. A gliding clone gets the glide's agent.
- Where only you can write the code, a blank function with the calls in
  comments: the tether's statuses (the donor's own calls, its articles by your
  names), the HUD (the calls the picked HUD takes) and a reader for each of
  your commands.
- What only a hand-written `fighter.toml` says (a `base_article`, `[kirby]`
  `first` and `model`, `[[kirby.motion]]` and `[[kirby.mesh]]`, `save_no`,
  `exhibit_year`) reaches the `Manifest` too, so a pack can drop the file and
  keep them, and so do article hurtboxes and platforms (`article_hurtbox`,
  `article_lvd`).
- `[[global_motion]]`, `[[grab]]`, `[hud]`, `[tether]`, `[partner_params]` and
  `[move_list]`, and `switch_with`, `partner` and `partner_with`, go in last.
  `register` leaves out any of them the installed Dionysus lacks and logs it,
  so the generated code checks nothing; it needs this release's
  `dionysus_api`.
- With the plugin flag: `register_css_entry` (CSK's call, one layout per
  costume) and `register_params` (ParamConfig's calls with the clone's kind).

Per item: `item!`, the `ItemManifest` and `register`, then one
`WAWA.common(..)` or `WAWA.owner_param(..)` call per value (`.set`, `.int`,
`.label`, `.hash`). An item with family
members registers the family instead (`register_item_family`).

A stage with doors or paused motions gets the door code of the engine's stage
template; other stages need no code. A menu pack gets `<folder>.setup`, a call
its Lua makes to set up the next battle.

With several parts of a kind, each part's functions carry its name
(`register_css_entry_wawa`); the first fighter is `fighter!`, the others a
plain `static`, since `fighter!` also names the crate's default fighter. The
entries picked on the Vtables tab follow after `register`: Smashline 2.0's calls
where it has one, `#[hook]` functions installed with `install_hooks!` for the
rest; an enemy's follow as plain functions, set on its kind right after
`enemy::clone`.

## Converting an added-slot moveset

Every moveset made for a vanilla slot ships its files under the base's own
name (`fighter/ganon/...`) at costumes the base does not have, with a
`<name>.marker` in each `model/body/cNN`, eight `ef_ganon_cNN.eff`, a
reslotter `config.json` and often a `ui_chara_db.prcxml`. The window says so
when it opens the folder. In this order:

- **Rename files** first: pick the base's name on disk, type the clone's.
  The base becomes the clone's base on the Identity tab.
- **Renumber costumes** second. With the clone's name typed in Resource name,
  pressing it alone does both.
- **Write fighter.toml**, then **Write config.json**. Entries of the old
  `config.json` named after the base are dropped, not merged.
- Last, rebuild the plugin from the Rust tab: the old `plugin.nro` hooks the
  base by kind and its marker files, and is left alone.

A `fighter/<name>/param/vl.prcxml` is not declared (it is a patch, never a
file); whether ARCropolis applies it to the clone's borrowed `vl.prc` is not
proven, so ship a `vl.prc` when the values matter.

## Values

Every table read from a prc file shows each name's value and bytes:

    hit_data/part           hash40   body   0x04dba80bb2
    param_cannonball/life   i32      180    0x000000b4

* A fighter's `vl.prc`: your own file's values. The Vanilla column is the
  game's default; a changed value is green.
* An item's `item_common`: put `item/common/param/param.prc` (extracted from
  the game) in **Values from** to see the base item's values.
* An item's `param.prc`: your own files, shown only. Change values in the file.

## Items that read a fighter's params

Some items take their numbers from a fighter (Steve's blocks read Steve's).
`item_owner_param` lists that fighter's values by name, with the bytes the
engine will write:

    param_pickelobject/life          i32   +518   3600   0x00000e10
    param_pickelobject/auto_damage   f32   +520   0.02   0x3ca3d70a

Click one, change the value, Add. The values are the game's defaults until the
fighter's own `vl.prc` is in the box. Change values that belong together: a
block lasting 600 frames needs `life` 600 and `auto_damage` 0.

## Engine versions

The window needs nothing installed. What the packs it writes need:

- The engine's `v2` module (`Manifest`, `fighter!`, `item!`): the Rust tab's
  code, `fighter.toml`, and the `[common]` and `[owner_params]` tables of
  `item.toml`. An older engine ignores them; a pack for it registers by hand
  (the engine's `DEPRECATED.md`).
- Newer than `0.2.1-beta.1`: two or more `[[item]]` or `[[stage]]` blocks in
  one file. That engine skips the whole file, so for it keep one item or stage
  per pack folder; the window writes a single one flat, which every engine
  reads.
- Newer than `0.4.2-beta.1`: `[[global_motion]]` and `[[grab]]`.
- Newer than `0.5.0-beta.1`: `[[article.hurtbox]]`, `[[article.lvd_vertex]]`,
  `[hud]`, `[tether]`, `switch` and `partner`.
- `CAP_COMMAND_INPUTS`: `[commands]` and `[[command]]`.
- Newer than `0.6.0-beta.1`: `menu.toml`; ladders, barrels, springs and doors
  (`0.6.0-beta.1` refuses a `stage.toml` with them); `dynamic_collisions` and
  `paused_motions`; item families; `[move_list]`; article statuses on
  `smashline::Agent` (older engines take them through `article(..).status()`).
- A `dionysus_api` that has `float` and `glide`: the float and the glide.

A `fighter.toml` with a feature the installed Dionysus lacks is refused
whole; in a plugin, `register` leaves that feature out instead. A call the
engine lacks prints `was not applied: EngineUnavailable` in the log.

## Stage packs

Four `stage.toml` keys change what the game does: `resource_place`, `bgm`,
`bgm_setting_no` and `bgm_selector`. `content_donor`, `content_donor_tree` and
`carry_donor_scenery` only steer the tools when writing `config.json`.

A stage is tuned by its files. `stageparam_<place>.stprm` is a prc file:
camera, wind, colour correction, Final Smash cameras. `render/render_param.prc`
is the post-processing. Blast zones and collision are in the `.lvd`.

- The game finds `.lvd` and `.stprm` by extension, so name those as you like;
  yours replaces the donor's. Stages with numbered sets (Wuhu Island) keep the
  donor's names.
- A `.stdat` is asked for by its file name, so yours keeps the donor's name
  inside your own folder, for example
  `stage/<place>/normal/param/zelda_greatbay.stdat` on a Great Bay donor. A
  `.stdat` named after your place is loaded and never read; the linter says
  so.
- The linter also warns when another installed mod replaces a file your stage
  borrows from the game: that combination loads a black screen, so ship your
  own copy.

## Menu packs

A menu pack is `menu.toml`, its compiled Lua under `ui/script/menu/<folder>/`
and its layouts under `ui/layout/`, with no `config.json`. Its modes show on
the page of the `Dionysus Modes` pack that comes with the engine. Every key
and call is in the engine's `docs/wiki/MENUS.md`; `custom_menus/template` is a
complete pack.

## Mii packs

A Mii pack adds hats and outfits to the Mii Fighter menus; it replaces none.
Every key is in the engine's `docs/wiki/MII_PARTS.md`.

### Files

| part | files |
| --- | --- |
| hat | `miihat/<id>/model/body/c00` to `c11`; swing bones in `miihat/<id>/motion/body/c00` |
| outfit | `fighter/<fighter>/model/<id>/c00` to `c11`, and `fighter/<fighter>/motion/<id>/c00` |
| hat icon | `ui/replace/mii_hat/mii_hat_0/mii_hat_0_<id>.bntx` |
| outfit icon | `ui/replace/mii_body/mii_body_0/mii_body_0_<icon name>.bntx` |
| names | `nam_mii_hat_<id>` and `nam_mii_body_<id>` in `ui/message/msg_name.xmsbt` |

- `c00` to `c11` are the twelve favourite colours; ship all twelve.
- An outfit's motion folder holds the base's `update.prc`, `ik.prc`,
  `flip.prc` and `scharge.prc`, plus `motion_list.bin` and `swing.prc` when
  the base has them.
- A Swordfighter outfit gets its base's sword trail; Dionysus copies the
  base's rows of the Mii fighters' `vl.prc`.
- **Swing flag** is the row's `swing_enabled`, not the swing bones, which
  come from `swing.prc`.
- `config.json` lists each part's folder and colour folders; the window and
  `lint_mii_pack.py --fix-config` write it.

### Head

| `model_type` | the Mii's head |
| --- | --- |
| `normal` | full hair |
| `hat` | hair trimmed to fit under a hat |
| `face_only` | face only, no hair |
| `term` | none: the hat is the whole head |

## Spirit packs

A spirit pack adds spirits and DLC spirit boards; it replaces none. Every key
is in the engine's `docs/wiki/SPIRITS.md`.

| part | files |
| --- | --- |
| spirit | a row in `spirit/ui_spirit_db.prcxml`, its battle and fighters in `spirit/ui_spirits_battle_db.prcxml`, its art placement in `spirit/ui_spirit_layout_db.prcxml` |
| pictures | `ui/replace/spirits/spirits_0/spirits_0_<id>.bntx`, `spirits_1`, `spirits_2` (and `spirits_3` when the base has one) |
| name | `spi_<id>` in `ui/message/msg_spirits.xmsbt` |
| board | a row in `spirit/spirits_board_special_param.prcxml` |
| board art | `ui/layout/menu/<folder>/spb_<id>/layout.arc`, named in `art` |
| own background | `ui/layout/patch/spirits_board_special_bg_NN/spirits_board_special_bg_NN/layout.arc`, `NN` the board's `layout_no` (11 and up) |

- No `config.json`: the pictures go in folders the game has.
- A copy of the base's pictures, renamed, shows as it is: start from those.
- `clone_pack_gui/data/spirit_db.tsv`, `spirit_battles.tsv`,
  `spirit_fighters.tsv`, `spirit_layouts.tsv` and `spirit_boards.tsv` hold
  every row of the game's tables (13.0.5), for the bases' values.

## make_clone_pack.py

```
python make_clone_pack.py --base mario --clone mycharacter --out config.json
python make_clone_pack.py --kind item --base killsword --clone myitem --out config.json
```

| option | meaning |
| --- | --- |
| `--base <name>` | the vanilla fighter or item to clone |
| `--clone <name>` | your clone's resource name |
| `--kind fighter\|item` | default `fighter` |
| `--out <file>` | write here instead of printing |
| `--pack-dir <dir>` | your mod folder; its files are declared as its own; with a `fighter.toml` inside, `--base`, `--clone` and the costume range come from it and a flag that disagrees is an error |
| `--color-start <n>`, `--color-count <n>` | the costumes, default those the pack ships, else 8 |
| `--merge` | keep the entries in `--out` that belong to other parts |
| `--kirby-copy-donor <fighter>` | use that fighter's Kirby copy model instead of the base's |
| `--kirby-copy-suffix <name>` | copy name suffix, default `fitkirby` |
| `--kirby-copy-donor-suffix <name>` | which of the donor's copy models is the hat, default found from its files |
| `--kirby-copy-motion-donor <fighter>` | also use that fighter's copy animations |
| `--verify-against <config.json>` | compare instead of writing |
| `--arc-index <dir>` | use another arc index |

The config mirrors the base's own directory tree from
`arc_index/arc_dir_files.tsv`:

- each directory the game loads for a costume (the costume itself, `camera`,
  `result`, `movie`, `kirbycopy`, and Joker's `append`) becomes the clone's,
  with the same files under the clone's names;
- each link (`cmn`, `camera`, the Kirby copy leaves) stays a link to the
  base's;
- effect files sit in every costume group;
- the base's Kirby hat is the clone's by default, its `flip.prc` and
  `update.prc` included; a pack that ships its own copy model, or names a
  donor, replaces it.

With `--pack-dir`, a file the pack ships is declared where the base keeps its
counterpart (a result-screen prop goes to `result/cNN`) and replaces the
base's:

- its own `ef_<clone>.eff` means none of the base's effects or trails, a
  `model.numdlb` none of the base's model files in that folder, a copy model
  none of the base's hat;
- a copy voice bank (`vc_kirby_copy_<clone>`) goes in every `kirbycopy/cNN`
  group;
- animations, cameras and sound files are borrowed one by one, so a voice bank
  without its `.tonelabel` gets the base's, and the crowd chant is the base's
  until you ship `vc_<clone>_cheer_cNN`;
- a costume the pack has no file for takes it from the nearest costume below
  that has it; past `c07` the base's `c00` is borrowed.

What cannot carry another name is loaded from the base by the engine at match
load: a `finalsmash/` tree, Joker's cut-in effect under `append/effect/`, and
the Final Smash movies of Joker, Hero, Sephiroth and Steve under
`prebuilt:/movie/`.

## lint_clone_pack.py

```
python lint_clone_pack.py "path/to/your/mod folder"
```

| option | meaning |
| --- | --- |
| `--arc-index <dir>` | use another arc index |
| `--cross-color-resource <name>` | an article folder every costume must have |

Prints `ERROR`, `WARN` and `INFO` lines; exit code 1 on any `ERROR`. It checks
declared files, costumes, Kirby copies and cameras.

Shares, read the way ARCropolis reads them:

- a target the pack also ships is an error (your file never loads), and so are
  a source that exists nowhere, a link to a directory that does not exist, a
  linked directory given members, and a costume directory that exists only as
  the parent of a link;
- a member that is neither shipped, in data.arc nor a share target is an error
  (the group never finishes loading), and so is a member ARCropolis never
  serves as a file: a `.prcxml` or `.xmsbt`, a tone inside a
  `<bank>.nus3audio/` folder, a dot-prefixed path.

Costumes and effects:

- the select screen offers costumes c00 to c(N-1): a fighter whose groups
  start higher, or have a gap, or a `color_start` in `fighter.toml`, is an
  error, and so is a costume group with no body `model.numdlb`;
- a shipped `ui_chara_db.prcxml` is an error in a clone pack; a vanilla
  item's files are a warning;
- a one-slot effect name (`ef_<clone>_c00.eff`) with no `ef_<clone>.eff` is an
  error, one beside a borrowed `ef_<clone>.eff` a warning (the pack's effects
  are not loaded); an effect model missing from some costume groups is a
  warning;
- a clone's select-screen pictures may sit under `ui/replace/chara/` or, as
  the DLC fighters' do, `ui/replace_patch/chara/` (a note: it needs an engine
  newer than 0.8.1-beta.2); one fighter's pictures in both trees are a
  warning, since a fighter reads one.

`fighter.toml` is read with the engine's rules (an unknown key or table is an
error with its line) and checked against the folders:

- a Mii Fighter base is a warning: clones of the Mii Fighters do not load
  yet;
- the base is a fighter, every `[[article]]` has its files, the costume count
  covers the body model, a `[kirby]` table has a copy model, and
  `staffroll = true` has its texture;
- a global motion's `animation` is shipped in some fighter's motion folder (a
  `victim` one in the clone's own); a `[[grab]]` status is a number or one of
  the engine's names;
- a `switch` group is checked against the `fighter.toml` of the packs beside
  it: a member none of them declares is a warning (a plugin may register it);
  two fighters on one base, an Ice Climbers member, or Pyra, Mythra or a
  Trainer Pokemon mixed with other bases are an error; a group on other bases
  and a Pyra/Mythra or Trainer fighter no group lists get a note;
- a `partner` is checked the same way, with a note for one on the clone's own
  base and for the named fighter's own pack;
- `[partner_params]` keys must be the Ice Climbers' own names; off popo a key
  other than `nana_delay` and `nana_opt_dst` gets a note, and a `nana_delay`
  above 15 a warning;
- a Lucas tether gets a note about its `air_catch_pose`;
- `item_hand` on Ivysaur is an error: it has no hand bones;
- `cpu_ai` must name a fighter with CPU AI, and a fighter whose AI has code
  for its own gauges, partners or inputs gets a note;
- an attack list or attack data under `fighter/<name>/ai/param/` (file or
  prcxml) gets a note; one of the two neither shipped nor shared, or in no
  costume group, is a warning (the CPU keeps the AI fighter's);
- an article with `original_code = false` and no model or `motion_list.bin` of its
  own is a warning, and so is `original_kind = false` on a source whose scripts
  check their own weapon kind (Toon Link's arrow, Samus's charge shot, ...);
- a base of fighter kind 94 or above with articles is a warning: Smashline
  2.0 refuses them;
- a `[move_list]` page without its `nam_peculiar` labels in `msg_name.xmsbt`,
  or a picture page without its texture, is a warning.

Items:

- `item.toml`, the base links and `param.prc` must agree;
- an item's or Assist's `motion_list.bin` that does not name its own folder at
  offset 8 is a warning (one copied from the base plays the base's
  animations), and so is an Assist folder missing from `new-dir-infos`.

When the pack folder holds its Rust source under `src/`, a custom work id past
a base's `_TERM` is warned about: a clone's work arrays are its base's size.

prcxml files (`lint_prcxml.py`, also run by the stage linter):

- a clone's `fighter/<name>/param/fighter_param.prcxml`,
  `fighter_param_motion.prcxml`, `common.prcxml` (and `item`, `etc`,
  `power_up`, `effect`, `sound`), its `vl.prcxml` (any field, its own included),
  its `fighter/<name>/ai/param/fighter_param.prcxml`,
  an item's `common_param.prcxml`, an enemy's `enemy/<name>/common.prcxml`, a
  stage's `item_switch_param.prcxml`, `stage_sound_settings.prcxml` and
  `stage_param.prcxml`, and the `param.prcxml` of an item, enemy or stage
  (keys of its own) are read as Dionysus reads them: a file that is
  not XML is an error, a missing row or a field the engine does not know is a
  warning, and a label, list or fixed field it leaves out gets a note;
- a prcxml for the shared file itself (`fighter/common/param/`,
  `fighter/common/ai/param/`, `item/common/param/`, `enemy/common/common.prcxml`,
  `param/sound/stage_sound_settings.prcxml`) is a warning: it changes the
  vanilla rows for every player. So is an item `param.prcxml` written for the
  shared row (ARCropolis applies it to the item's own `param.prc`).
- any other `.prcxml`, `.stprmxml` or `.stdatxml` in a clone's `param` folders
  or a stage's `render` folders: a note when Dionysus patches its borrowed
  file, a warning when nothing reads it (not in the game, not shipped, not
  shared).

## lint_stage_pack.py

```
python lint_stage_pack.py "path/to/your/mod folder"
python lint_stage_pack.py "path/to/your/mod folder" --write-config
```

| option | meaning |
| --- | --- |
| `--write-config` | write `config.json` from the files on disk, then check |
| `--write-bank-id` | give the pack's sound bank a free id, then check |
| `--arc-index <dir>` | use another arc index |

Checks `stage.toml`, the trees, the sound bank and sequence, the stage-select
art, `config.json` and the mods installed beside the pack. Several stages are
checked in turn, and one `config.json` holds them all. `stage_bank_ids.py` and
`stage_sqb_tones.py` are data it reads.

- Ladders, barrels, springs and doors are read with the engine's rules: a
  value it refuses is an error, a key it ignores a warning.
- A missing model set or motion, a set drawn twice or also bound in
  `config_stage.toml`, and doors or paused motions with no `plugin.nro` are
  warnings.
- Stage-select icons under `ui/replace_patch/stage/`, as the patch-era
  stages' are, get a note (an engine newer than 0.8.1-beta.2 reads them
  there); one stage's icons in both trees are a warning, since a stage reads
  one.
- `secret_command` other than `l`, `r` or `l_r` is an error. `secret_of`
  naming the stage itself, a place not in data.arc, or Boxing Ring or
  Minecraft World (which have a secret of their own) is a warning; a form the
  stage lacks gets a note.
- `normal_tree` other than `normal` or `battle` is an error, and so is
  `normal_tree = "battle"` without a `stage/<place>/battle/` tree; a normal
  tree it would never read is a warning. `config.json` is then written for
  the battle tree alone.
- `hazards` other than `true` or `false` is an error.
- `items_start` other than `donor` or `all`, or an `items_off` or `items_on`
  that is not a list of names, is an error. A name no stage can leave out, or
  one in both lists, is a warning; letting in what the donor leaves out is a
  note.

## lint_menu_pack.py

```
python lint_menu_pack.py "path/to/your/mod folder"
```

| option | meaning |
| --- | --- |
| `--arc-index <dir>` | use another arc index |

- `menu.toml` is read with the engine's rules: an error means the engine
  skips the whole file.
- Every `menu.toml` in the mods folder is read in the engine's order: a code,
  sequence id or mode id another pack took first, or a list past its limit
  (32 modes, 64 codes, 16 layouts, 64 patches, 64 preloads), is an error. It lists your
  modes' rows on the page and warns when the Dionysus Modes pack is
  missing.
- Scripts must be in the pack and compiled with 4-byte floats; a mode with no
  `runs_as` needs `enter` in its script.
- A picture layout needs `blyt/<folder>.bflyt`, and every layout's
  `timg/__Combined.bntx` must start on a 4096-byte boundary, or the main menu
  stops at load.
- A main menu `[[layout]]` or a mode `button` the pack does not ship is an
  error: older Dionysus releases crash at the main menu, current ones leave
  it out.
- Popup rows another pack also adds, popup booleans that are not `true` or
  `false`, movie paths past 62 bytes and `.lua` files in the pack are
  reported.
- `[[gallery]]` and `[[gallery_item]]` follow the engine's limits (names 64
  bytes, text 1024, group 64, sources 256, costume 255, music a song id); an
  item whose gallery no installed pack declares is a warning.

## lint_mii_pack.py

```
python lint_mii_pack.py "path/to/your/mod folder"
```

| option | meaning |
| --- | --- |
| `--arc-index <dir>` | use another arc index |
| `--fix-config` | write each part's folders into `config.json` first |

- `mii.toml` is read with the engine's rules: an error means the engine skips
  the whole file.
- An id the game already has, or a base it does not have, is an error.
- A missing colour folder, motion file, icon or name is reported.
- Each colour folder and the motion folder must hold every file the base's
  own folders have (`model.xmb`, `dark_model.numatb`, `motion_list.bin`, ...),
  not only the ones a replacement mod changes: a new part has no game copy to
  fall back on, and loading it can hang. A missing one is an error.
- A Swordfighter outfit whose base is not a Swordfighter outfit is a
  warning: it gets its base's sword trail, and only Swordfighter outfits
  have one.

## lint_spirit_pack.py

```
python lint_spirit_pack.py "path/to/your/mod folder"
```

- The `spirit/` prcxml files, and an older `spirit.toml`, are read with the
  engine's rules: an error means the engine skips them. A spirit or board in
  both is an error.
- An id the game already has, or a base it does not have, is an error.
- A field the base's table does not have, or a value of the wrong kind, is a
  warning: the engine leaves it out.
- Missing pictures (`ui/replace/spirits/spirits_N/spirits_N_<id>.bntx`, the
  sizes the base has) and a missing `spi_<id>` in
  `ui/message/msg_spirits.xmsbt` are reported.
- A board whose base is not one of the game's eleven boards, or whose id is
  one of theirs, is an error. A background that is not a board's, spirits that
  are neither the game's nor this pack's, a field the board row lacks or a
  value of the wrong type are warnings.
- An `art` layout the pack does not ship, or one without its `banner` and
  `card` panes, is a warning; so is a `layout_no` from 11 whose background the
  pack does not ship, or that another installed pack ships too.
- `clone_pack_gui/data/spirits.tsv` lists the game's spirits by id, number,
  rank, type and English name, for picking a `base`.

## lint_enemy_pack.py

```
python lint_enemy_pack.py "path/to/your/mod folder"
```

| option | meaning |
| --- | --- |
| `--fix-config` | write each enemy's folders into `config.json` first |
| `--fix-motion-list` | make each `motion_list.bin` name its enemy's folder |

- `enemy.toml` is read with the engine's rules: an error means the engine
  skips the whole file.
- A folder missing from `config.json` and a motion list naming another
  folder are errors; an enemy with no model is reported.

## What else is in this folder

- `clone_pack_gui/data/`: fighter, item and weapon kinds, music playlists, the
  fighter param words, `ParamLabels.csv`, which names the hashes in a prc, and
  the `vtable_*.tsv` tables behind the Vtables tab. The fighter and weapon
  addresses, slot names and notes are incredibleplays'
  [`smash-vtables`](https://github.com/theincredibleplayer/smash-vtables)
  (13.0.4); the item, enemy and common tables and the signatures were read off
  the game's code.
- `clone_pack_gui/data/params/`: the game's param values (13.0.5) the prcxml
  files tab starts from. A row table has one line per fighter, item or stage
  and one column per field, with the types on the second line; `vl.tsv`,
  `item_param.tsv` and `fighter_common.tsv` hold one value per line. They open
  in any spreadsheet.
- `docs/`: the parameter field lists for game version 13.0.4.
- `arc_index/`: the file and folder paths inside `data.arc` (13.0.4), and
  `arc_dir_files.tsv`, which files each fighter and item directory loads.
  Paths only, no game data. Set `SSBU_ARC_INDEX` or pass `--arc-index` to use
  another.
- `backups/`: appears once the window has written over a file. Safe to empty.

## Licence

GPL-3.0. See `LICENSE`.
