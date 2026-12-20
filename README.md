# PhoneBox StreamDeck Tab
Stream Deck in PhoneBox Project in HTML

A Stream Deck page for PhoneBox:

<img width="601" height="383" alt="image" src="https://github.com/user-attachments/assets/20be831b-fc72-4daa-8e03-2dbf8ac27b18" />

Screenshots with made-up PhoneBox StreamDeck Tab; OBS Studio, Volume, Microphone,Selection du microphone, Discord et Discord: salon actuel


<img width="604" height="379" alt="image" src="https://github.com/user-attachments/assets/290322f5-d7a7-485e-90b5-4b6301a38b68" />

Screenshots with made-up PhoneBox StreamDeck Tab; OBS Studio, Volume, Microphone,Selection du microphone, Discord et Discord: salon actuel connected on a vocal.


<img width="635" height="306" alt="image" src="https://github.com/user-attachments/assets/04a381c5-4152-4bc9-a7da-837c16804d41" />

Community add-on. It is not part of PhoneBox and not affiliated with its author. It only uses PhoneBox's public local API (/api/push, /api/settings) and its Custom HTML widget, so the PhoneBox app and agent are unchanged.



Install

How it works

Need to create/use your Twitch application ID Client from https://dev.twitch.tv/console

Need to create/use your Twitch OAth Token on the OAth Ywitch Page from https://twitchtokengenerator.com


You need to put this in the HTML code here:


// === VARIABLES EN DUR ===  

STEP 1 : https://dev.twitch.tv/console    create application to have your ID Client --- 

STEP 2 : https://twitchtokengenerator.com  And generate your OAth by putting your ID Client of your application --

  var TWITCH_USER = "USERTWITCH";
  
  var TWITCH_CHANNEL = "NAMECHANNEL";
  
  var TWITCH_TOKEN = "oauth:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx";
  
// ========================


Put the HTML code in the HTML Widget.




Requirements

Windows 10 or 11 and PhoneBox 0.9.24 or newer, with the agent running.

Privacy

Everything runs on your PC and talks only to the PhoneBox agent on 127.0.0.1, except:


Troubleshooting

Thanks

Thank you to everyone who helped make this tab better, with code, reports or ideas:
@ersinkoc, for PhoneBox itself.

License
MIT.

MIT License

Copyright (c) 2026 PhoneBox Games Tab contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


