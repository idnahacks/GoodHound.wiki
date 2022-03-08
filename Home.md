# GoodHound
```
   ______                ____  __                      __
  / ____/___  ____  ____/ / / / /___  __  ______  ____/ /
 / / __/ __ \/ __ \/ __  / /_/ / __ \/ / / / __ \/ __  / 
/ /_/ / /_/ / /_/ / /_/ / __  / /_/ / /_/ / / / / /_/ /  
\____/\____/\____/\__,_/_/ /_/\____/\__,_/_/ /_/\__,_/   
                                                         

            Attackers think in graphs  
                Defenders think in actions
                    Management think in charts
```

## About the project
GoodHound came about because I had a need to perform a repeatable assessment of attack paths using Bloodhound.  
I found that when used in a defensive way BloodHound was so good at identifying attack paths in a domain I was faced with several thousand to process with each review, with no way to dedup the findings I had already logged in previous reviews.

I wanted a way to programmatically find attack paths, and to display these in a prioritised order, beginning with the amount of users exposed to each path.  This meant that I could find the key points in the network that would allow me to advise the remediation teams with __actions__ that would help to mitigate the attack paths that the most users were able to use.  

I also wanted to be able to extract some summary management information, in order to be able to log these over time. This could help to demonstrate to management improvements over time using __charts__.  

Finally I wanted a way to plumb the paths found back into Bloodhound to be presented with the all to familiar and easy to read attack path __graph__ that Bloodhound has always done so well.  

This is a working project, and my first ever attempt at a real tool. I'm grateful for any feedback you may have, whether that's bugs, issues, feature requests or general usage questions. Just log an issue and I'll do my best to accomodate.