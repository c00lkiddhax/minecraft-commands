Repeating Command Block — Always Active

```
/execute as @e[type=minecraft:snowball,tag=!grenade_ball] at @s if entity @p[distance=..4,nbt={SelectedItem:{components:{"minecraft:custom_data":{grenade_item:1b}}}}] run data merge entity @s {Tags:["grenade_ball"],Invisible:1b}
```

1st Chain Command Block — Always Active

```
/execute as @e[type=minecraft:snowball,tag=grenade_ball,tag=!has_tracker] at @s run summon minecraft:item_display ~ ~ ~ {Tags:["grenade_tracker"],item:{id:"minecraft:green_concrete",count:1},transformation:{scale:[0.5f,0.5f,0.5f],translation:[0f,0.25f,0f],left_rotation:[0f,0f,0f,1f],right_rotation:[0f,0f,0f,1f]}}
```

2nd Chain Command Block — Always Active

```
/execute as @e[type=minecraft:snowball,tag=grenade_ball] at @s run tp @e[type=minecraft:item_display,tag=grenade_tracker,limit=1,sort=nearest] ~ ~ ~
```

3rd Chain Command Block — Always Active

```
/tag @e[type=minecraft:snowball,tag=grenade_ball,tag=!has_tracker] add has_tracker
```

4th Chain Command Block — Always Active

```
/execute as @e[type=minecraft:item_display,tag=grenade_tracker] at @s unless entity @e[type=minecraft:snowball,tag=grenade_ball,distance=..1.5] run scoreboard players add @s grenade_fuse 1
```

5th Chain Command Block — Always Active

```
/execute as @e[type=minecraft:item_display,tag=grenade_tracker,scores={grenade_fuse=1..99}] at @s run particle minecraft:smoke ~ ~0.4 ~ 0.05 0.05 0.05 0.01 2
```

6th Chain Command Block — Always Active

```
/execute as @e[type=minecraft:item_display,tag=grenade_tracker,scores={grenade_fuse=100..}] at @s run summon minecraft:tnt ~ ~ ~ {fuse:0}
```

7th Chain Command Block — Always Active

```
/kill @e[type=minecraft:item_display,tag=grenade_tracker,scores={grenade_fuse=100..}]
```

Chat Command 1

```
/scoreboard objectives add grenade_fuse dummy
```

Chat Command 2

```
/give @s snowball[custom_name={text:"Grenade",color:"green",bold:true,italic:false},item_model="slime_ball",custom_data={grenade_item:1b}] 16
```
