### Planned MVC
##### Check Actions
- Create an input where the user describes their actions they did today
- We will convert their input to an array, and check for specific words
>- This will be done by using 2 arrays, one for good words and one for bad. We will iterate through and check if they included those words in their array, and give or take points accordingly
>- Updated, now using a hashmap recommended by Mort for more efficient iteration
- Based on the words detected, we will determine how much social credit they receive
- ![HTML](https://files.catbox.moe/tmiwy5.png)
- As of right now, we are mainly just [checking individual strings](https://github.com/zenxha/m22-2-social-credit-farmers/blob/a87b73218e0734d7faea675b85b2ad7a3ca08bcd/src/main/java/com/social_credit_farming/controllers/ActionsController.java#L22-L23) in the user input, but we plan to [use arrays](https://github.com/zenxha/m22-2-social-credit-farmers/blob/a87b73218e0734d7faea675b85b2ad7a3ca08bcd/src/main/java/com/social_credit_farming/controllers/ActionsController.java#L18-L20) to check for more words in a more efficient way, but we are still learning how to do that
##### Nuclear War
- Ping pong based 2 player game
- 2 sides, China and America, with the ping pong ball being a nuke
- Currently 2 player, but with deployed site we aim to make an online version where each person gains social credit, or have an artificial player instead
- Score will be based on who wins, could include a timer and depending on length social credit is awarded accordingly
>- Since this is more game focused, we are thinking of using java script as our main method of coding point tallying and the game
- ![HTML](https://files.catbox.moe/hz09x5.png)

### Usage
- With a focus on earning social credit, this will provide a more real world application of what they did
- They will be able to do actions in the real world, and in doing so they can earn social credit on our site, which can be later spent to receive actual physical items
- Ping Pong game makes a heavy topic more light hearted, can serve to calm people down while also being a fun little game to play and earn social credit on our website

### Planning
- [Ticket](https://github.com/zenxha/m22-2-social-credit-farmers/projects/1#card-77691741) created for hashmap string checker with subsections on input, control, and algorithm development
- [Ticket](https://github.com/zenxha/m22-2-social-credit-farmers/projects/1#card-77942919) created for ping pong game, will likely follow tutorial and play around with code to fit with project theme