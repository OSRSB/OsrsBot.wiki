This page is likely to change dramatically in the future, but the scripts themselves should remain universally compatible regardless of the manner of creation.

A script comes with a script manifest that provides data for the script itself. This data will be visible on the script selector page. 



![Manifest Code Example](https://i.imgur.com/2t7xpLa.png)
![Script Selector Example](https://i.imgur.com/gX6lS6I.png)

This is data is then followed by the class declaration and the class itself will always contain its own sort of main method named loop().
You may fill loop with whatever logic you wish for your script to execute and scripts will execute in the order they are loaded up, so once one scripts loop finishes it will begin the next loop.


![Code Example of a basic script](https://i.imgur.com/QFwuKFB.png)
