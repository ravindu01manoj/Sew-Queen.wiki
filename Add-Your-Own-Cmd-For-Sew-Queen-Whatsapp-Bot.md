<div aline="center">
<h1> Add Your Own Cmd For Sew Queen Whatsapp Bot </h1>
</div>

### store your command [gists.github.com](https://gist.github.com/)
> Normal Text Command ✏
```js
let DataPack = require('sew-queen-pro');
let SewQueen = require('sew-queen-pro/sources/dc/handler');
let Details = require('sew-queen-pro/sources/dc/Details');
let { MessageType, MessageOptions, Mimetype, GroupSettingChange, ChatModification } = require('@ravindu01manoj/sew-queen-web');
let WorkType = Details.WORKTYPE == 'public' ? false : true

var Disc = 'input your commnad discription' // ඔබගේ කමාම්ඩ් එකෙහි ඩිස්ක්‍රිප්ශන් එක ඇතුලත් කරන්න...
var OUT = 'input Your Command Output' // ඔබගේ කමාන්ඩ් එකෙන් ලැබිය යුතු ප්‍රතිපලය ඇතුලත් කරන්න...

SewQueen.IntroduceCMD({pattern: 'yourcmd ?(.*)', fromMe: WorkType, desc: Disc},( async (message, input) => {
  await message.client.sendMessage(message.jid, OUT, MessageType.text);
}));
```
***
> Normal Image Command ✏
```js
let DataPack = require('sew-queen-pro');
let SewQueen = require('sew-queen-pro/sources/dc/handler');
let Details = require('sew-queen-pro/sources/dc/Details');
let { MessageType, MessageOptions, Mimetype, GroupSettingChange, ChatModification } = require('@ravindu01manoj/sew-queen-web');
let WorkType = Details.WORKTYPE == 'public' ? false : true
let axios = require('axios');
let { SendMessageImage } = require('sew-queen-pro/sources/dc/cmd/dl')

var img = 'https://i.ibb.co/tbhqFz5/IMG-20211120-WA0048.jpg' // Input Your Image Derect Url ඔබගේ රූපයක ඩිරෙක්ට් ලින්ක් එකක් ඇතුලත් කරන්න
var Disc = 'input your commnad discription' // ඔබගේ කමාම්ඩ් එකෙහි ඩිස්ක්‍රිප්ශන් එක ඇතුලත් කරන්න...
var OUT = 'input Your Command Output' // ඔබගේ කමාන්ඩ් එකෙන් ලැබිය යුතු ප්‍රතිපලය ඇතුලත් කරන්න...

SewQueen.IntroduceCMD({pattern: 'yourcmd ?(.*)', fromMe: WorkType, desc: Disc},( async (message, input) => {
        var sew = await axios.get(img, {responseType: 'arraybuffer'})
        await SendMessageImage(message,Buffer.from(sew.data), OUT)
}));
```
