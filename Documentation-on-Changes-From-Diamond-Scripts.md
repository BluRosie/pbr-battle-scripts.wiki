For all intents and purposes, the only differences that I am considering as somewhat significant are the new commands.  Even then, they don't change the flow of the scripts and it seems as if they can be safely ignored or that it triggers some sort of action to happen with the models.


`waza_seq_rev` is identical to Diamond's (or rather, all of the scripts are)

`be_seq_rev` differs in these scripts, difference noted next to script and checked off when documented:
- [x] 148.s - [this constant changes from 0x841C to 0x8841C (some other flag is set in VAR_06)](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/be_seq_rev/148.s#L14).  this is actually the same thing as the [heart gold script](https://github.com/BluRosie/hgss-moves/blob/gen5/movescripts/battleeffectscripts/148.s#L15)
- [x] 168.s - [same bit changes in this constant 0x1C to 0x8001C in VAR_06](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/be_seq_rev/168.s#L18).  this is also the same thing as the [heart gold script](https://github.com/BluRosie/hgss-moves/blob/gen5/movescripts/battleeffectscripts/168.s#L19)
- [x] 176.s - [same thing here](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/be_seq_rev/176.s#L15).  also reflected in the [heart gold script](https://github.com/BluRosie/hgss-moves/blob/gen5/movescripts/battleeffectscripts/176.s#L16)
- [x] 265.s - [cmd_DB here](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/be_seq_rev/265.s#L23) and [here](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/be_seq_rev/265.s#L33).  cmd_DB does not appear to have a heart gold equivalent

`sub_seq_rev` differs in these scripts:
- [x] 003.s - [run away check is skipped over here, this goto is added](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/003.s#L18)
- [x] 007.s - [some check is replaced here with a check for snore, nightmare, fling, and natural gift](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/007.s#L22-L28).  heart gold adds [last resort, psycho shift, and fake out on top of that](https://github.com/BluRosie/hgss-moves/blob/gen5/movescripts/battlesubscripts/007.s#L23-L30)
- old check was ``if IF_NOTMASK, VAR_10, 0x8000, _00DC``
- [x] 009.s - [this check used to be different](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/009.s#L45-L48).  this is now the same as the [heart gold check](https://github.com/BluRosie/hgss-moves/blob/gen5/movescripts/battlesubscripts/009.s#L46-L49)
- old check was ``if IF_NOTMASK, VAR_06, 0xF000000, _013C``
- [x] 018.s - [4 cmd_DB added and 2 cmd_DD added to this script](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/018.s).  cmd_DD does not appear to have a heart gold equivalent
- [x] 021.s - [this 1 hp check was added](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/021.s#L29). this is also in [heart gold](https://github.com/BluRosie/hgss-moves/blob/gen5/movescripts/battlesubscripts/021.s#L30)
- [x] 027.s - [cmd_DD added here](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/027.s#L30)
- [x] 037.s - [check for own tempo and a few other status2 checks taken out that would have been right at the beginning of this one](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/037.s#L11).  this script is now identical to the [one in heart gold](https://github.com/BluRosie/hgss-moves/blob/gen5/movescripts/battlesubscripts/037.s)
- old check taken out:
```
    if IF_NOTEQUAL, VAR_05, 0x5, _005C // beginning of the new script
    abilitycheck 0x0, BATTLER_ADDL_EFFECT, ABILITY_OWN_TEMPO, _0194 // endscript
    ifmonstat IF_MASK, BATTLER_ADDL_EFFECT, MON_DATA_STATUS_2, 0x7, _0194 // endscript
    if IF_MASK, VAR_SIDE_EFFECT_ACTIVE_BATTLER, 0x8, _0194 // endscript
    goto _0134 // now _00D8
```
- [x] 055.s - [3 cmd_DB added](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/055.s#L53)
- [x] 068.s - [this cmd_DB added](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/068.s#L28)
- [x] 085.s - [this cmd_DB added](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/085.s#L25)
- [x] 089.s - [this cmd_DB added](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/089.s#L28)
- [x] 111.s - [this cmd_DB added](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/111.s#L28)
- [x] 112.s - [this cmd_DB added](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/112.s#L21)
- [x] 134.s - [this cmd_DB added](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/134.s#L40)
- [x] 146.s - [this cmd_DB added](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/146.s#L22)
- [x] 173.s - [2 cmd_DB added](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/173.s#L17), other [here](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/173.s#L26)
- [x] 179.s - [this cmd_DB added](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/179.s#L22)
- [x] 219.s - [this cmd_DB added](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/219.s#L23)