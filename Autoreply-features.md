Under certain conditions, Patrick can automatically reply to your messages. <BR>
The code for these features is found [here](https://github.com/Casper1123/Patrick-Bateman-Discord-Bot/blob/main/Cogs/ListenerCog.py).
### Letter only
If Patrick sees a message consisting of only a single letter that he recognises, he will reply to it with the next letter in the alphabet.
### Number
If Patrick sees a message that starts with a number, he'll reply to it with that number + 1. <BR>
*Conversion isn't perfect and is prone to errors.*
### A random saying
Patrick has a small chance to reply to your message with something random he has in store.
<BR>
### Message content replier
If Patrick sees that your message has some piece of text in it, he might reply with something. <BR>
<BR>
This works as follows: <BR>
 Triggers and Replies are bundled together under a name (an 'alias'). <BR>
 Patrick looks through his stored aliases to see if the message contains one of said alias' triggers. <BR>
 If so, he takes a random reply for that alias and stores it. <BR>
 Once he's done with every alias, he picks a random reply he has stored and sends it. <BR>
 Replies have Weight to them, which partially determines the likelyhood that the reply is selected for an Alias. <BR>
 *To see how this works, please reference [ListenerCog.py](https://github.com/Casper1123/Patrick-Bateman-Discord-Bot/blob/main/Cogs/ListenerCog.py) and [ReplyManager.py](https://github.com/Casper1123/Patrick-Bateman-Discord-Bot/blob/main/Managers/ReplyManager.py).*
