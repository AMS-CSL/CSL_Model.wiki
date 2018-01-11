> attribute is a property of an agent while variable is not a property of an agent but is a result of some calculation or an initial value of an assumption. 

# Netlogo Model

These variable names are as they are used in the Netlogo Model. 
> The variables as used in GAMA are in the next section.

### Global

|Scope| Category | name    | description    |
|---| --- | --- | --- |
|global | Agent | inhabitant | an agent living in the defined study area of the model
|   | Agent   |peer | each agent has a list of other agents who become peer(s) if they satisfy a given criteria. They are a subset of `inhabitants`

### Inhabitant

|Scope| Category | name    | description    |
|---| --- | --- | --- |
Inhabitant| Attribute | inhabitant's_travel_mode_preference | a randomly assigned mode as agent's preferred mode
Inhabitant| Attribute | inhabitant's_travel_mode | a randomly assigned mode as agent's  current mode, could be different from agent's preferred mode
Inhabitant | Attribute | travel_mode_preference | ---
Inhabitant | Attribute| inhabitant's_current_peers | ---
Inhabitant | Attribute| list_of_other_inhabitants_ inhabitants_inhabitant_is_currently_peer_of | ---
Inhabitant | Attribute| list_of_other_inhabitants_ inhabitants_inhabitant_was_currently_peer_of | ---
Inhabitant | Attribute | travel_mode | ---
Inhabitant | variable | relative_difference_in_travel_mode_preference | ---
Inhabitant | variable | relative_difference_in_travel_mode | ---
Inhabitant | variable | relative_difference_home-work distance | ---
Inhabitant | variable | relative_difference_to_current_peers_travel_mode | ---
Inhabitant | variable | inhabitant_relative_travel_speed | ---
Inhabitant | variable| max_difference_travel_mode | ---

### Needs calculation

|Scope| Category | name    | description    |
|---| --- | --- | --- |





# GAMA Model

The GAMA model will have `inhabitant` species. These species analogous to the inhabitants of the net logo model.

|Scope| Category | name    | description    |
|---| --- | --- | --- |
Inhabitant | Attribute | mode_preferred | A mode preferred by the agent 
Inhabitant | Attribute | mode_selected | A mode selected by the agent
Inhabitant | Attribute | distance_work | ---
Inhabitant | Attribute | distance_peer | ---
