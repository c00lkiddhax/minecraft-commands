Put this command in the first repeating block always on:
```
/execute as @a[nbt={SelectedItem:{components:{"minecraft:custom_data":{magnet_core:1b}}}}] at @s run tag @e[type=minecraft:snowball,distance=..3] add core_magnet_ball
```

Put this command in the second repeating block always on:
```
/execute as @e[type=minecraft:snowball,tag=core_magnet_ball] at @s run tp @e[type=minecraft:item,distance=..10] ~ ~ ~
```

Put this command in the chat :
```
/give @s snowball[custom_name=[{text:"MAG",color:"red",bold:true,italic:false},{text:"NET",color:"blue",bold:true,italic:false}],item_model="heavy_core",custom_data={magnet_core:1b}]
```
