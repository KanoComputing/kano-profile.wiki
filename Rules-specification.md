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
##### Example
    "multipliers": {
      "highest_score": 0.01,
      "longest_snake": 0.1,
      "total_length": 0.02,
      "total_number_of_apples": 0.01,
      "total_score": 0.0001
    }
  },
#### make-pong
  "make-pong": {
    "level": {
      "1": 5,
      "2": 5,
      "3": 7,
      "4": 7,
      "5": 10,
      "6": 10,
      "7": 20,
      "8": 20,
      "9": 35,
      "10": 35,
      "11": 55,
      "12": 55,
      "13": 75,
      "14": 75,
      "15": 86
    },
    "multipliers": {
      "shared": 1
    }
  },
#### kano-draw
  "kano-draw": {
    "level": {
      "1": 5,
      "2": 5,
      "3": 7,
      "4": 7,
      "5": 10,
      "6": 10,
      "7": 20,
      "8": 20,
      "9": 35,
      "10": 35,
      "11": 55,
      "12": 55,
      "13": 75,
      "14": 75,
      "15": 86
    },
    "multipliers": {
      "shared": 1
    }
  },
#### terminal-quest
  "linux-story": {
    "level": {
      "1": 5,
      "2": 5,
      "3": 7,
      "4": 7,
      "5": 10,
      "6": 10,
      "7": 20,
      "8": 20,
      "9": 25,
      "10": 25,
      "11": 30,
      "12": 30,
      "13": 35,
      "14": 35,
      "15": 40,
      "16": 40
    }
  },
#### make-minecraft
  "make-minecraft": {
    "level": {
      "1": 5,
      "2": 7,
      "3": 10,
      "4": 10,
      "5": 20,
      "6": 20,
      "7": 35,
      "8": 35,
      "9": 55,
      "10": 55,
      "11": 75,
      "12": 80,
      "13": 93
    },
    "multipliers": {
      "shared": 1
    }
  },
#### kano-settings
  "kano-settings": {
    "multipliers": {
      "completed": 1
    }
  }
}
***