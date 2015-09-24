Rules implementation can be found [here](https://github.com/KanoComputing/kano-profile/tree/master/rules).

***

## Avatars

__Judoka (1, 2 & 3)__: level 1  
__VideoDude (1 & 2)__: level 2  
__Gumps (1 & 2)__: level 3  
__PongBot (1 & 2)__: level 4  
__Minecrafter (1 & 2)__: level 5  
__Conductor (1 & 2)__: level 6  
__Kano Kin (1 & 2)__: level 7  

***

## Badges

__Badge name__: [APP] [RULE]  

#### Application
__Bugs buster__: [kano-feedback] [bugs submitted >= 1]  
__Feedbacker__: [kano-feedback] [starts >= 1]  
__remote_roamer__: [vnc] [starts >= 1]  
__Staying super__: [kano-updater] [starts >= 3]  

#### Easter Eggs
__File Finder__: [easter eggs] [starts >= 1]  

#### In game
__Block builder__: [make-minecraft] [level >= 5]  
__Amazing architect__: [make-minecraft] [level >= 9]  

__Pong painter__: [make-pong] [level >= 2]  
__Rule breaker__: [make-pong] [level >= 7]  

__Appetite for apples__: [make-snake] [num apples >= 100]  

__Folderton hero__: [terminal-quest] [level >= 14]

__Lightshow Legend__: [make-light] [level >=8]

#### General
__Computer commander__: level 1  
__Minecraft master__: [make-minecraft] [level == MAX]  
__Music marvel__: [make-music] [level == MAX] **NOT AVAILABLE**    
__Pong Pro__: [make-pong] [level == MAX]  
__Snake survivor__: [make-snake] [level == MAX]  
__Video voyager__: [kano-video"] [level == MAX] **NOT AVAILABLE**   

#### Numbers
__100 blocks__: [-] [num blocks >= 100]  
__1000 blocks__: [-] [num blocks >= 1000]  

__First challenge__: [-] [num challenges >= 1]  
__5 challenges__: [-] [num challenges >= 5]  
__10 challenges__: [-] [num challenges >= 10]  
__25 challenges__: [-] [num challenges >= 25]  
__50 challenges__: [-] [num challenges >= 50]  

#### Online
__Sharing Apprentice__: [-] [num shares >= 1]   
__Sharing Master__: [-] [num shares >= 5]    
__Sharing Sensei__: [-] [num shares >= 10]   
__Mixtape Master__: [make-music] [num shares >= 1]   
__Community champion__: [-] [num shares >= 5] **IN USE?**  
__Staff pick__: [-] [online_staff_picks >= 1] **IN USE?**    
__Talent tracker__: [-] [online_you_follow >= 10] **IN USE?**    

***

## Environments
__Arcade hall__: [make-pong] [level == MAX]  
__Concert hall__: [make-music] [level == MAX] **NOT AVAILABLE**    
__Jungle__: [make-snake] [level == MAX]  
__Space__: [-] [num_offline_badges >= 30] **IN USE?**    
__Dojo__: level 1  
__Video set__: [kano-video] [ level == MAX] **NOT AVAILABLE**  
__Minecraft__: [make-minecraft] [level == MAX]  

***

## Levels

__Level 1__: 0  
__Level 2__: 150  
__Level 3__: 300  
__Level 4__: 500  
__Level 5__: 800  
__Level 6__: 1300  
__Level 7__: 1600  
__Level 8__: 2200  

***

## XP

XP calculation can be found [here](https://github.com/KanoComputing/kano-profile/blob/master/kano_profile/badges.py#L21)
#### make-snake
##### Levels
level 1: 5  
level 2: 5  
level 3: 10  
level 4: 10  
level 5: 20  
level 6: 35  
level 7: 55  
level 8: 70  
level 9: 90  
##### Multipliers
highest score: 0.01  
longest snake: 0.1  
total length: 0.02  
total number of apples: 0.01  
total score: 0.0001  
##### Example
level: 5 (5 + 5 + 10 + 10 + 20 = 50)  
highest score: 30 (30 * 0.01 = 0.3)  
longest snake: 15 (15 * 0.1 = 1.5)   
total length: 200 (200 * 0.02 = 4)  
total number of apples: 17 (17 * 0.01 = 0.17)  
total score: 380 (380 * 0.0001 = 0.038)  
**total** = int(50 + 0.3 + 1.5 + 4 + 0.17 + 0.038) = int(56.008) = **56**   

#### make-pong
##### Levels
level 1: 5  
level 2: 5  
level 3: 7  
level 4: 7  
level 5: 10  
level 6: 10  
level 7: 20  
level 8: 20  
level 9: 35  
level 10: 35   
level 11: 55  
level 12: 55  
level 13: 55  
level 14: 75  
level 15: 75  
level 16: 86  
##### Multipliers
shared: 1  

#### kano-draw
##### Levels
level 1: 5  
level 2: 5  
level 3: 7  
level 4: 7  
level 5: 10  
level 6: 10  
level 7: 20  
level 8: 20  
level 9: 35  
level 10: 35   
level 11: 55  
level 12: 55  
level 13: 75  
level 14: 75  
level 15: 86    
##### Multipliers
shared: 1  

#### terminal-quest
##### Levels
level 1: 5  
level 2: 5  
level 3: 7  
level 4: 7  
level 5: 10  
level 6: 10  
level 7: 20  
level 8: 20  
level 9: 25  
level 10: 25   
level 11: 30  
level 12: 30  
level 13: 35  
level 14: 35  
level 15: 40   
level 16: 40   

#### make-minecraft
##### Levels
level 1: 5  
level 2: 7  
level 3: 10  
level 4: 10  
level 5: 20  
level 6: 20  
level 7: 35  
level 8: 35  
level 9: 55  
level 10: 55   
level 11: 75   
level 12: 80  
level 13: 93     
##### Multipliers
shared: 1  

#### kano-settings
##### Multipliers
completed: 1   
***

#### kano-updater
##### Multipliers
updated: 20
***