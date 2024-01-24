## 👋Hello World

### ℹ️Description:
Unfortunately, you can no longer play music with other bots due to YouTube copyright reasons. Now let’s build one ourselves with Discord Bot Maker.

### 🧱Requirements:
- [DBM v: 2.1.7](https://store.steampowered.com/app/682130/Discord_Bot_Maker/)
- [DBM Mods: Actions, Events, Extensions](https://github.com/dbm-network/mods)

### ⚠️Note:
- Do not change the text parameter. The text must be called `title`.

### 📖Tutorial:
- Create an API key here: [YouTube Data API v3](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwik6-TS-_WDAxUR9AIHHeQ4BxUQFnoECBQQAQ&url=https%3A%2F%2Fconsole.cloud.google.com%2Fapis%2Flibrary%2Fyoutube.googleapis.com%3Fhl%3Dde&usg=AOvVaw3DvEpkiGfpvNDxc2KKOJBp&opi=89978449)
- - Replace all `APIKEY` with your YouTube v3 API key.

### 🖼️Images:

<img src="https://github.com/Zerofour04/Zero-DiscordBot-DBM/assets/60815764/079bc92e-cb96-4a24-bd19-adb334d03e43" alt="drawing" width="750"/>
<img src="https://github.com/Zerofour04/Zero-DiscordBot-DBM/assets/60815764/0eedf238-ec05-45c1-a85e-38e2f33a56f7" alt="drawing" width="500"/>

### 🧾Code (Just copy & paste):
```
{
  "name": "play",
  "permissions": "NONE",
  "permissions2": "NONE",
  "restriction": "1",
  "_id": "RBEuW",
  "actions": [
    {
      "queueObject": null,
      "varName0": null,
      "info": "2",
      "storage": "1",
      "varName": "isplaying",
      "name": "Store Queue Info"
    },
    {
      "storage": "2",
      "varName": "playing",
      "comparison": "1",
      "value": "false",
      "branch": {
        "iftrue": "0",
        "iffalse": "3",
        "iffalseVal": "1"
      },
      "name": "Check Variable"
    },
    {
      "source": "EoPHx",
      "type": "true",
      "name": "Call Command/Event"
    },
    {
      "channel": "0",
      "varName": "",
      "message": "",
      "buttons": [],
      "selectMenus": [],
      "attachments": [],
      "embeds": [
        {
          "title": "",
          "url": "",
          "color": "#DC00FF",
          "timestamp": "false",
          "imageUrl": "",
          "thumbUrl": "",
          "description": "Ich versuche, deinen Song abzuspielen...",
          "fields": [],
          "author": "",
          "authorUrl": "",
          "authorIcon": "",
          "footerText": "",
          "footerIconUrl": ""
        }
      ],
      "reply": true,
      "ephemeral": true,
      "tts": false,
      "overwrite": false,
      "dontSend": false,
      "editMessage": "0",
      "editMessageVarName": "",
      "storage": "0",
      "varName2": "",
      "name": "Send Message"
    },
    {
      "storage": "2",
      "varName": "bot_pause",
      "changeType": "0",
      "value": "1",
      "name": "Control Variable"
    },
    {
      "storage": "2",
      "varName": "bot_pause",
      "name": "Save Variable"
    },
    {
      "member": "1",
      "varName": "",
      "info": "4",
      "varName2": "",
      "branch": {
        "iftrue": "2",
        "iffalse": "0",
        "iftrueVal": "10"
      },
      "name": "Check If Member"
    },
    {
      "channel": "0",
      "varName": "",
      "message": "",
      "buttons": [],
      "selectMenus": [],
      "attachments": [],
      "embeds": [
        {
          "title": "",
          "url": "",
          "color": "#DC00FF",
          "timestamp": "false",
          "imageUrl": "",
          "thumbUrl": "",
          "description": "Bitte trete einem Sprachkanal bei!",
          "fields": [],
          "author": "",
          "authorUrl": "",
          "authorIcon": "",
          "footerText": "",
          "footerIconUrl": ""
        }
      ],
      "reply": true,
      "ephemeral": true,
      "tts": false,
      "overwrite": false,
      "dontSend": false,
      "editMessage": "0",
      "editMessageVarName": "",
      "storage": "0",
      "varName2": "",
      "name": "Send Message"
    },
    {
      "name": "End Action Sequence"
    },
    {
      "channel": "0",
      "varName": "",
      "name": "Join Voice Channel"
    },
    {
      "token": "",
      "user": "",
      "pass": "",
      "url": "https://www.googleapis.com/youtube/v3/search?part=snippet&q=${slashParams(\"title\")}&type=video&key=APIKEY",
      "path": "items[0].id.videoId",
      "storage": "1",
      "varName": "ID",
      "debugMode": "1",
      "headers": "",
      "reUse": "1",
      "name": "Store Json From WebAPI"
    },
    {
      "token": "",
      "user": "",
      "pass": "",
      "url": "https://www.googleapis.com/youtube/v3/search?part=snippet&q=${slashParams(\"title\")}&type=video&key=APIKEY",
      "path": "items[0].snippet.title",
      "storage": "1",
      "varName": "title",
      "debugMode": "1",
      "headers": "",
      "reUse": "1",
      "name": "Store Json From WebAPI"
    },
    {
      "token": "",
      "user": "",
      "pass": "",
      "url": "https://www.googleapis.com/youtube/v3/search?part=snippet&q=${slashParams(\"title\")}&type=video&key=APIKEY",
      "path": "items[0].snippet.thumbnails.high.url",
      "storage": "1",
      "varName": "thumbnails",
      "debugMode": "1",
      "headers": "",
      "reUse": "1",
      "name": "Store Json From WebAPI"
    },
    {
      "token": "",
      "user": "",
      "pass": "",
      "url": "https://www.googleapis.com/youtube/v3/videos?id=${tempVars(\"ID\")}&part=contentDetails&key=APIKEY",
      "path": "items[0].contentDetails.duration",
      "storage": "1",
      "varName": "duration",
      "debugMode": "1",
      "headers": "",
      "reUse": "1",
      "name": "Store Json From WebAPI"
    },
    {
      "storage": "1",
      "varName": "duration",
      "conversion": "2",
      "storage2": "1",
      "varName2": "durationSTRING",
      "name": "Convert Variable"
    },
    {
      "storage": "1",
      "varName": "durationSTRING",
      "info": "1",
      "info2": "PT",
      "value": "",
      "storage2": "1",
      "varName2": "durationSTRING",
      "name": "Variable Pattern MOD"
    },
    {
      "storage": "1",
      "varName": "durationSTRING",
      "info": "1",
      "info2": "H",
      "value": " hours ",
      "storage2": "1",
      "varName2": "durationSTRING",
      "name": "Variable Pattern MOD"
    },
    {
      "storage": "1",
      "varName": "durationSTRING",
      "info": "1",
      "info2": "M",
      "value": " minutes ",
      "storage2": "1",
      "varName2": "durationSTRING",
      "name": "Variable Pattern MOD"
    },
    {
      "storage": "1",
      "varName": "durationSTRING",
      "info": "1",
      "info2": "S",
      "value": " seconds ",
      "storage2": "1",
      "varName2": "durationSTRING",
      "name": "Variable Pattern MOD"
    },
    {
      "query": "${slashParams(\"title\")}",
      "voiceChannel": "0",
      "varName": "",
      "storage": "2",
      "varName2": "playing",
      "type": "0",
      "volume": "45",
      "leaveOnEmpty": true,
      "leaveOnEnd": true,
      "name": "Play Music"
    },
    {
      "queueObject": null,
      "varName0": null,
      "info": "6",
      "storage": "1",
      "varName": "1",
      "name": "Store Queue Info"
    },
    {
      "trackObject": "1",
      "varName": "1",
      "info": "5",
      "storage": "1",
      "varName1": "user2",
      "name": "Store Track Info"
    },
    {
      "trackObject": "1",
      "varName": "1",
      "info": "1",
      "storage": "1",
      "varName1": "trackthumb",
      "name": "Store Track Info"
    },
    {
      "trackObject": "1",
      "varName": "1",
      "info": "3",
      "storage": "1",
      "varName1": "trackauth",
      "name": "Store Track Info"
    },
    {
      "trackObject": "1",
      "varName": "1",
      "info": "5",
      "storage": "1",
      "varName1": "user3",
      "name": "Store Track Info"
    },
    {
      "member": "2",
      "varName": "user3",
      "info": "2",
      "storage": "1",
      "varName2": "membername",
      "name": "Store Member Info"
    },
    {
      "member": "2",
      "varName": "user2",
      "info": "31",
      "storage": "1",
      "varName2": "avatarpic",
      "name": "Store Member Info"
    },
    {
      "queueObject": null,
      "varName0": null,
      "info": "4",
      "storage": "1",
      "varName": "progress",
      "name": "Store Queue Info"
    },
    {
      "channel": "0",
      "varName": "",
      "message": "",
      "buttons": [],
      "selectMenus": [],
      "attachments": [],
      "embeds": [
        {
          "title": "🎶Zur Warteschlange hinzugefügt:",
          "url": "",
          "color": "#DC00FF",
          "timestamp": "false",
          "imageUrl": "",
          "thumbUrl": "${tempVars(\"thumbnails\")}",
          "description": "**Track:**\n[${tempVars(\"title\")}](https://www.youtube.com/watch?v=${tempVars(\"ID\")})\n\n**Zeitleiste:**\n${tempVars(\"progress\")}\n**Hinzugefügt von:** ${tempVars(\"user2\")}\n**Quelle:** ${tempVars(\"trackauth\")}",
          "fields": [],
          "author": "77er DJ // Gamergroup",
          "authorUrl": "",
          "authorIcon": "https://media.discordapp.net/attachments/517028743357792258/1183854365472198727/Bestes-modified.png?ex=65aec34b&is=659c4e4b&hm=922f826d0e8f1d2303102d0eab68f8c4a9f842477a6696859643acf4db1c8263&=&format=webp&quality=lossless&width=608&height=608",
          "footerText": "Developed & Designed by Ben // 04",
          "footerIconUrl": ""
        }
      ],
      "reply": true,
      "ephemeral": false,
      "tts": false,
      "overwrite": false,
      "dontSend": false,
      "editMessage": "0",
      "editMessageVarName": "",
      "storage": "0",
      "varName2": "",
      "name": "Send Message"
    }
  ],
  "comType": "4",
  "parameters": [
    {
      "name": "title",
      "description": "YouTube video title or link.",
      "type": "STRING",
      "required": true,
      "choices": null
    }
  ],
  "description": " Spielt Musik ab."
}
```