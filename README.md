# Science Bowl Buzzer Room

Practice for the National Science Bowl: read-aloud questions, a buzzer, NSB answering rules, fixed packets, and online rooms.

Live site: https://hibozo12.github.io/buzzer-room/

Files:
- `index.html` - the whole app
- `questions.json` - the question bank

Online rooms pass messages through free public MQTT relay servers (EMQX, shiftr.io and HiveMQ public brokers), several at once so one going down does not end a game. The page loads MQTT.js 5.17.0 (MIT license) from jsDelivr, with unpkg as a backup. The host's page runs the game, so keep it open, and share its audio on a call if you want everyone to hear the reading. Room traffic is visible to anyone who knows the room code, so use first names only.
