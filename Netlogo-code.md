The entire model can be divided into 3 main blocks:
1. Peer Calculations
2. Need Calculations
3. Uncertainty Calculations

## Peer Calculations
Agents “interact” mainly with their peer network. Agents compare their experiences, decisions and preferences with their peers. The outcome determines their satisfaction level as well as the uncertainty they experience. Their relative satisfaction level and relative uncertainly then determine their behavioral strategy.
First, all agents select peers.

### 1. To select peers
Peers will be selected every time step (or before every relevant decision). Selecting peers is based on the following four factors:

  * _difference in travel mode preference_ (so if agents have the same preference hey are more likely to become peers)  Travel mode preference is fixed throughout the simulation and will be set randomly at the start of the simulation)

  *   _difference in travel mode selected_, so if agents have the same travel mode they are more likely to become peers). Travel mode is variable and is calculated every time step (potentially even several times in one time step- every time an agent needs to decide on a new travel.

* _distance between my home and home of potential peer_ (so if agents live near each other they are more likely to become peers) .

*  _relative difference in home-work distance_ (so if agents travel similar distance too work they are more likely to become peers) .

These four factors will then we used to calculate a difference score expressed as the difference between the agent and a potential peer. The 5 agents with the lowest “difference” score will be selected as peers.  

```
Travel mode (and travel mode preferences) are expressed as:
1 = bike; 
2 = walk; 
3 = Public Transport;
4 = car
```

The following code is from how I calculated things in Netlogo.

```
 
repeat (count inhabitant) [ ask one-of inhabitant with [ already_selected_peers? = false ] [ select_peers ] ]
    let prey other inhabitant
    if prey != nobody
       [ set already_selected_peers?      true 
         ask prey   [    ]
```

## Needs Calculations

## Uncertainty Calculations