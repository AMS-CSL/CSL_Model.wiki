# Model Discription

The model can be divided into several main blocks:

1. Peer Calculations
2. Need Satisfaction Calculations
3. Uncertainty Calculation
4. Behavioral Strategy Calculation

## 1. PEER CALCULATIONS

Agents “interact” mainly with their peer network. Agents compare their experiences, decisions and preferences with their peers. The outcome determines their satisfaction level as well as the uncertainty they experience. Their relative satisfaction level and relative uncertainly then determine their behavioral strategy.

First, all agents select peers.
Peers will be selected every time step (or before every relevant decision). Selecting peers is based on the following four factors:

* <u>difference in travel mode preference_</u> (so if agents have the same preference hey are more likely to become peers)  Travel mode preference is fixed throughout the simulation and will be set randomly at the start of the simulation)

* <u>difference in travel mode selected_</u>, so if agents have the same travel mode they are more likely to become peers). Travel mode is variable and is calculated every time step (potentially even several times in one time step- every time an agent needs to decide on a new travel.

* <u>distance between my home and home of potential peer_</u> (so if agents live near each other they are more likely to become peers) .

* <ins>_relative difference in home-work distance_</ins> (so if agents travel similar distance too work they are more likely to become peers) .

These four factors will then we used to calculate a difference score expressed as the difference between the agent and a potential peer. The 5 agents with the lowest “difference” score will be selected as peers.

```vbnet
Travel mode (and travel mode preferences) are expressed as:
1 = bike;
2 = walk;
3 = Public Transport;
4 = car
```

The following code is from how I calculated things in Netlogo.

```vbnet

repeat (count inhabitant) [ ask one-of inhabitant with [ already_selected_peers? = false ] [ select_peers ] ]
    let prey other inhabitant
    if prey != nobody
       [ set already_selected_peers?      true
         ask prey   [    ]
```

## 2. NEEDS SATISFACTION CALCUALTIONS

Agent calculate an need satisfaction which is build up out of:
•**Social need**
Social need has to do with satisfaction related to doing things similar and superior to peers/others
•**Personal need**
Personal satisfaction has to do with what one likes to do
•**Existence need**
Existence  need satisfaction has to do with
These three needs are then joint in an overall need satisfaction calculation and compared to the “aspiration level” of the agent (to calculate the “relative overall need satisfaction”). The aspiration level is fixed throughout the simulation and randomly set per agent at the beginning. The value is between 0-1.

### Social need satisfaction calculations

An agent social need satisfaction relates to the level of satisfaction an agent gets from a specific choice in relation to the choices made by its peers. Agents generally feel more satisfied with their own choices when their choice is relatively similar to that of its peers, while at the same time they feel more satisfied when they are performing slightly better than their peers.
These two factors(similarity and superiority) are calculated to calculate the social need satisfaction. Similarity is based on selected travel mode, whereas superiority is based on travel-speed (so travel time/ travel distance). Values are between 0 and 1. With 0 being the best and 1 the worst

#### **Similarity among peers**

```vbnet
to calculate_similarity_to_peers
     ifelse (abs (inhabitant_travel_mode – [travel_mode ] of myself)) = 0
[ set relative_difference_to_current_peers_travel_mode  0 ]
  [ ask inhabitant_current_peers
[  set relative_difference_to_current_peers_travel_mode
               ( (abs (inhabitant_travel_mode – [travel_mode ] of myself )) / max_difference_travel_mode)
;;travel mode can be 1,2,3 or 4.. max difference is therefore 3; if A is 1 and B is 4
set similar_to_peers_ratio     (( sum  [ relative_difference_to_current_peers travel_mode] of inhabitant_current_peers)   /    (count   inhabitant_current_peers) )
```

#### **Superiority to peers**

```vbnet
to calculate_superiority_to_peers
    ifelse ( inhabitant_relative_travel_time   >   ((  sum [inhabitant_relative_travel_time   ] of inhabitant_current_peers)   /    (count inhabitant_current_peers)))
          [ set superior_to_peers_ratio  0 ]
          [ set superior_to_peers_ratio ( inhabitant_relative_travel_time  / (( sum [inhabitant_relative_travel_speed   ] of inhabitant_current_peers) / (count inhabitant_current_peers)) ) ]
end
```

**Social Need satisfaction**
 The total social need satisfaction is then calculated as the average of the two values. Being similar and superior to peers are equally important. The ratio will be between 0-1.

```vbnet
  to calculate_social_need_satisfaction
    set inhabitant_social_need_satisfaction ((superior_to_peers_ratio + similar_to_peers_ratio) / 2)
  end
```

## PERSONAL NEED SATISFACTION CALCULATIONS

-to calculate_personal_need_satisfaction
The personal satisfaction an agent experiences relates to doing what one loves. In general, agents feel more satisfied with their choices if they are (more) similar to their preferred activities.
Here, the personal need satisfaction relates to travel mode and preferred travel mode.

```vbnet
to calculate_personal_need_satisfaction
ifelse (abs ([inhabitant_travel_mode] of myself – [inhabitant_travel_mode_preference ] of myself)) = 0
   [ set relative_difference_to_current_peers_travel_mode  0 ]
   [ set relative_difference_to_current_peers_travel_mode
( (abs ([ inhabitant_travel_mode ] of myself – [inhabitant_travel_mode_preference ] of myself )) / max_difference_travel_mode)
end

```

## EXISTENCE NEED SATISFACTION CALCULATIONS

The existence need satisfaction an agent experiences relates to the economic means of existence. Here, this is interpreted as being efficient with one time and is therefore expressed as relative speed with which on travels to work/home.

-to calculate_existence_need_satisfaction

```vbnet
to calculate_existence_need_satisfaction
ifelse ( inhabitant_relative_travel_speed   =<   relative_speed_per_travel_mode )
  [set inhabitant_existence_need_satisfaction 0 ]
  [set inhabitant_existence_need_satisfaction (inhabitant_relative_travel_speed/ speed_per_travel_mode )]
end
```

## Total need satisfaction calculations & Ratio

Agents then calculate the overall need satisfaction level as a combination of the three need satisfaction levels times their respective relative importance. The relative importance per need are set at the beginning of the simulation and are the same for all agents (they are global variables) and do not change throughout the simulation. For this case, I think it makes sense that the relative importance of the needs are equal, so all 0.33.
Ps: remember that for all need satisfaction levels 0 = the best, and 1 = the worst

```vbnet
to calculate_overall_need_satisfaction
   set  inhabitants_overall_need_satisfaction
      ( ( inhabitant_relative_importance_for_existence_need    *   inhabitant_existence_need_satisfaction )  +
         ( inhabitant_relative_importance_for_social_need        *    inhabitant_social_need_satisfaction )     +
         ( inhabitant_relative_importance_for_personal_need    *    inhabitant_personal_need_satisfaction ))
end
```

The overall need satisfaction level is then related to the agent aspiration level. The aspiration level is an agent variable which fixed throughout the simulation and differs per agent. The aspiration level is randomly set between 0 and 1.
In order to calculate the relative overall need satisfaction in an intuitive manner, the overall need satisfaction is subtracted from 1.

```vbnet
to calculate_relative_overall_need_satisfaction
    ifelse ( ( 1 - inhabitant_overall_need_satisfaction )  >  inhabitant_aspiration_level)
         [ set inhabitant_overall_need_satisfaction_aspiration_level_ratio    0.75 ]
         [ set inhabitant_overall_need_satisfaction_aspiration_level_ratio    0.25 ]
end
```

## UNCERTAINTY CALCULATIONS

Agents experience uncertainty from two factors: 1) difference between their travel speed expectation from that of their peers, and 2) difference between their current travel mode and that of their peers. Basically, the higher the similarity with their peers in relation to their expectations and their choices, the less uncertain they feel.  

 All inhabitants start with a memory of travel speed per travel mode, this can be based on average speed per travel mode. The memory of agents relates to their cognitive effort and differs between agents. The range is from 1-10 items. Every time an agent travels to work, the memory is updated by deleting the oldest memorised event and adding the newest memory. The expected travel speed for the next trip is then calculated through a linear function of the memorised travel speeds. 

 

Both factors are calculated as follows: 

### 6a To Calculate difference between agent's speed expectation from that of its peers

First, calculate the expected travel speed for the next trip (per travel mode) using a simple linear function:

```vbnet


```

## BEHAVIORAL STRATEGY CALCULATIONS