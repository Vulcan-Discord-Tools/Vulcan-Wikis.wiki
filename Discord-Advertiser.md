▼ License key received from the developer
```javascript
license_key = '123',
```
▼ License token received from the developer

```javascript
license_token = 'gAAAAAB1iR03g2i6xmbNRqQPpWToRu3q6Oihge59tkwKDqbRKHuJ67UoOVbLPM7A7uSGvbJBiUsnST2-HwV-yYXpVXnzRRh9eQ3D8E3TVsu15JSGMmzzmzEahEaYbUsgiJ4tvYCCwr-4d8mKqSPBw0SQhatH6Wmf_IV1u8GfQVZdjVsz3CpZXSNhb_YP79iaEME-4ua3yTqbMGhg0CQcBHsFZ_OCqkMIyhg==',
```
▼The main Discord token of the tool. The tool works in a two-tier system, main and slaves tokens. You put the main token in settings.py and **attach it to all 
 target servers manually**, all other tokens are placed in tokens.txt. The main token is the observer.
```javascript
main_token = 'O1q7ouk_f7dVQ',
```
▼ In this setting you can enter all servers rank IDs that are to be ignored.
```javascript
ignored_roles = ['946699293987860490', '8595237341421896092'],
```
The tool can run on several servers simultaneously. Just add another line here.<br>
catch_type:<br>
-- REACT: only who react to the specific message<br>
-- WELCOME: Catch all users who join via WELCOME CHANNEL to the server<br>
-- MENTION: Catch all users who will be mentioned in target channel id<br>
examples: <br>
 'target server ID' : ['REACT:MESSAGE_ID'],<br>
or<br>
 'target server ID' : ['WELCOME:CHANNEL_ID'],<br>
or<br>
 'target server ID' : ['MENTION:CHANNEL_ID'],<br>

▼ **Remember to add your message text and match the Target server ID with: "servers_messages"**
```javascript
target_servers = {
 '12354654546' : ['REACT:946771171288940584'],
 '45612376869' : ['WELCOME:1167712281940111'],
},
```

▼  you can also listen multiple catch events in the same server:
```javascript
target_servers = {
 '12354654546' : ['REACT:946771171288940584', 'WELCOME:144353473234532'],
},
```

if you wanna embed, use generator: https://embed.rauf.wtf/ and put generated link in text<br>
if you wanna hide embed link: https://ghostbin.com/vuScu/raw<br>
**Line break = \n**<br>
examples: <br>
▼  'target server ID' : 'your message for this server, link, emojies or what you want',<br>
```javascript
servers_messages = {
 '12354654546' : 'text message123',
 '45612376869' : 'text message123',
},
```
▼ Max messages per token, used token will be added to the end of stock list (cooldown) and bot will switch to other tokens.<br>
Recommended by tokens quality: Low: 1, Mid: 5, Good: 10, High: 30
```javascript
messages_per_token = 5,
```
▼ Token cooldown time after each sent message. The value in seconds will be randomized between the minimum and maximum.
```javascript
min_delay_afterdm = 5,
max_delay_afterdm = 10,
```
▼ If the token is not on the target server, we can try to join it (True - on, False - off)<br>
**There is a very high possibility that the token will encounter a request to resolve HCaptcha. Our tool can do this, but it needs an external solver for it. We currently support Anti-Captcha.com and CapMonster.cloud.**
```javascript
auto_join = False,
```

▼ Add invite links for all target servers
```javascript
servers_joinslink = {
 '12354654546' : 'VP2UDXn',
 '45612376869' : 'QW2UDrr',
},
```

▼ anti-captcha.com or capmonster.cloud
```javascript
captcha_provider = 'anti-captcha.com',
```
▼ API key from Captcha Provider website
```javascript
captcha_apikey = 'b7e7dd2524f54e7a0bdb3ec2e0e604f3',
```
▼ We support rotation http/socks4/socks5 proxies if you want use proxies, you must remember that Discord have really good protect against proxies, like only few providers will work like: https://bit.ly/3JJpdcK
<br> examples:
```javascript
proxy = None, - proxyless mode
proxy = 'http://login:password@domain.com:1234', - auth domain proxy
proxy = 'http://login:password@127.0.0.1:1234', - auth ip proxy
```
