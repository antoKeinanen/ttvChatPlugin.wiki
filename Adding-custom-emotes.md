1. Make sure the plugin has run at least once.
2. Download the picture you want to use as png _(I have not tested other formats)_ and scale it down to 20x20 pixels. Also rename the file to reflect the emote.
3. Put the picture into `texture/assets/minecraft/textures/custom`.
4. Go to `texture/assets/minecraft/font` and edit `default.json`. Add the following lines:
> ```json
> {
>     "type": "bitmap",
>     "file": "minecraft:custom/EMOTE_FILENAME.png",
>     "ascent": 9,
>     "height": 9,
>     "chars": ["\uE009"]
> }
> ```
> Just remember to change the file field and the char to be unique hex number field.
5. Go to server folder and in it to `plugins/TtvChat subfolder`.
6. In the `config.yml` and add the emote names to there, Make sure they are in the same order as in `default.json`.
7. Upload the resorcepack to the server. [guide](https://www.youtube.com/watch?v=rjBJD1caRlA)
8. Restart the server.

# Testing
To test if you have added the custom emotes correctly run `/listemotes` on the server as a player.