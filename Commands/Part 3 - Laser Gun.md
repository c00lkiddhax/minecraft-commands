Put this in the repeating command block always on:
```
/execute as @a[nbt={SelectedItem:{components:{"minecraft:custom_data":{laser_gun:1b}}}}] unless items entity @s weapon.mainhand *[charged_projectiles~{items:{contains:[{components:{"minecraft:custom_data":{laser_ammo:1b}}}]}}] run item modify entity @s weapon.mainhand {function:"minecraft:set_components",components:{"minecraft:charged_projectiles":[]}}
```
Put this in the first chain command block always on:
```
/execute as @e[type=minecraft:arrow,nbt={inGround:0b,ShotFromCrossbow:1b}] at @s if entity @p[distance=..4,nbt={SelectedItem:{components:{"minecraft:custom_data":{laser_gun:1b}}}}] run tag @s add laser_beam_arrow
```

Put this in the second chain command block always on:
```
/execute as @e[type=minecraft:arrow,tag=laser_beam_arrow] at @s run particle minecraft:sonic_boom ~ ~ ~ 0 0 0 0 1 force
```

Put this in the third chain command block always on:
```
/execute as @e[type=minecraft:arrow,tag=laser_beam_arrow] at @s as @e[type=!minecraft:player,type=!minecraft:arrow,type=!minecraft:item,distance=..2.5] run damage @s 25 minecraft:sonic_boom
```
Put this in the fourth chain command block always on:
```
/kill @e[type=minecraft:arrow,tag=laser_beam_arrow,nbt={inGround:1b}]
```

Put this command in the chat:
```
/give @s crossbow[custom_name={text:"LASER GUN",color:"red",bold:true,italic:false},enchantment_glint_override=true,custom_data={laser_gun:1b}]
```
Put this command in the chat:
```
Command 7 (chat):
/give @s arrow[custom_name={text:"LASER AMMO",color:"aqua",bold:true,italic:false},enchantment_glint_override=true,custom_data={laser_ammo:1b}] 64
```
