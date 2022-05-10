`waza_seq_rev` is identical.  Nothing needs to be done

`be_seq_rev` differs in these scripts, difference noted next to script and checked off when documented:
- [x] 148.s - [this constant changes from 0x841C to 0x8841C (some other flag is set in VAR_06)](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/be_seq_rev/148.s#L14)
- [x] 168.s - [same bit changes in this constant 0x1C to 0x8001C in VAR_06](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/be_seq_rev/168.s#L18)
- [x] 176.s - [same thing here](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/be_seq_rev/176.s#L15)
- [x] 265.s - [cmd_DB here](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/be_seq_rev/265.s#L23) and [here](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/be_seq_rev/265.s#L33)

`sub_seq_rev` differs in these scripts:
- [x] 003.s - [run away check is skipped over here, this goto is added](https://github.com/BluRosie/pbr-battle-scripts/blob/main/battle_scripts/sub_seq_rev/003.s#L18)
- [ ] 007.s
- [ ] 009.s
- [ ] 018.s
- [ ] 021.s
- [ ] 027.s
- [ ] 037.s
- [ ] 055.s
- [ ] 068.s
- [ ] 085.s
- [ ] 089.s
- [ ] 111.s
- [ ] 112.s
- [ ] 134.s
- [ ] 146.s
- [ ] 173.s
- [ ] 179.s
- [ ] 219.s