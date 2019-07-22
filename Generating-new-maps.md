## Server setup:
1. Do a normal Clusterio install ( see readme at https://github.com/Danielv123/factorioClusterio )
2. Run the following commands:

       node client.js manage shared plugins uninstall clusterioMod
       node client.js manage shared plugins add https://github.com/Godmave/clusterioTrainTeleports
       node client.js manage shared plugins add https://github.com/Danielv123/playerManager

## Edit client.js to generate maps using map-gen-settings.json and map-settings.json
1. navigate to line 351 where it says `console.log("Creating save .....");`
2. change the `let factorio = child_process.spawn(...)` section to the following:




       let factorio = child_process.spawn(
            './' + config.factorioDirectory + '/bin/x64/factorio', [
              '-c', instancedirectory + '/config.ini',
              // '--create', instancedirectory + '/saves/save.zip',
              '--start-server-load-scenario', 'Hotpatch',
              '--server-settings', instancedirectory + '/server-settings.json',
              '--rcon-port', Number(process.env.RCONPORT) || instconf.clientPort,
              '--rcon-password', instconf.clientPassword,
              '--map-gen-settings', './map-gen-settings.clusterio.json',
              '--map-settings', './map-settings.clusterio.json'
          ], {
              'stdio': ['pipe', 'pipe', 'pipe']
          }
        );
(all that has been added are the two lines that add the two params --map-gen-settings and --map-settings)

## Generate map-gen-settings.json and map-settings.json
1. open the map generator, path from the main menu is play -> new game -> map exchange string (at the bottom) -> import and paste in the following string

       >>>eNpjYBBksGBgZgCCBnsQ5mBJzk/MAbIcGBgcgPiAA1dyfkFBa
       pFuflEqsjBnclFpSqpufiaq4tS81NxK3aTE4lQQF4KBpmYW5eehm
       8BaXJKfhypSUpSaWrx6lZYdTCN3aVFiXmZpLrpeBkbFbD+WF0CHg
       /D/egaF//9BGMh6APQLCIOBgz0DI1AMBliTczLT0hgYFBxDQ68CD
       WKwZ2RkrBZZ5/6waoo9I0SNngOU8QAqciAJJuIJY/g54JRSgTFMk
       MwxBoPPSAyIpSVAK6CqOBwQDIhkC0iSkVHXWeb1IzMumJYUe8ZEo
       1ADrZXCILfzADUwMsGJWTNBYCfMKwxIToBI3bRnPHsGBN7YQ3RIg
       ggBPiCxoAeFpSDDAHOaHcwYEQfGNDD4BvPJYxjjsj26P4ABYQMyX
       A5EnAARrAxwI4EuY4QyIx0gEpIIWaBWIwZk61MQnjsJs/EwktVob
       sCMA2QvoImoIAU8F8ieFDgBSluIELzADuM51DswMyDAB3uGSIHZs
       gACwJfj<<<

2. change the dimensions to what is required for the day's map (advanced tab)
3. tweak the settings based on the feedback from the previous day 
4. preview the map and once you are happy, load it and make sure the spawn is at least slightly safe
5. run the following command 

`/c game.write_file('file.txt',game.table_to_json(game.parse_map_exchange_string(game.get_map_exchange_string())))`

6. open the script_output folder in your factorio folder and open file.txt - it will look like this:

`{"map_settings":{ ...<MAP_SETTINGS> ... },"map_gen_settings":{ ...<MAP_GEN_SETTINGS>... }}`

7. copy the `{ ...<MAP_SETTINGS> ... }` section and create a new file called 'map-settings.clusterio.json' and save it in the same location as client.js
8. copy the `{ ...<MAP_GEN_SETTINGS> ... }` section and create a new file called 'map-gen-settings.clusterio.json' and save it in the same location as client.js

## Start Clusterio master and client and generate the map save
1. Run `node master.js` to start the master
2. Run `node client.js start <NEW_NODE_NAME>` where e.g. `<NEW_NODE_NAME> = Axanar`. The client should automatically stopped saying save generated in stdout
3. Rename the save file `\instances\<NEW_NODE_NAME>\saves\hotPatch.zip` to `<NEW_NODE_NAME>.zip`
4. Upload save to new node server