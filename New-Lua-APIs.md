# Play as an Opponent
Yes, as of V1.5, I've finally add Play as the Opponent Gameplay changer. <br>
but, there are changes you need to make for Play as the Opponent Changer. <br>
<br>
If there is any Custom Notetypes script (Lua & Haxe) that has a same function or similar to Hurt Note. <br>
Please change `mustPress` to `playable` if you are planning to add the Play as the Opponent support. <br>
Otherwise, It will also count as the Normal Note which it will confused the Players. <br>
<br>
Here is the Lua Script API for it: `playAsOpponent`
<br>
# Extra Keys
This is too advanced for me to explain it but the API for that is `keyCount`
# Lunar Engine Version
I added it because I am sick and tired of updating the versions for Kade type Watermark so I added this in.<br>
`versionLE`