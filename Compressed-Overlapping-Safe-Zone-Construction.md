# Notes
* Sbar - a list of parts that all have an element in the safe region
* send {...} -> p - sends a MPI communication {...} (through PCU in XGCm) to process p
* Maps used here were hash maps in the load balancing for XGCm thus access/inserts are ~O(|Sbar|)

# Assumptions
1. Each element on a part is marked as safe/unsafe.
2. Each element knows the owner of the element.
3. Owner of an element knows the parts that have a copy of the element.
* If each part knows the remotes of each element, then a direct approach can be taken instead of the fan-in fan-out used below

# Algorithm
```
//Fan-in/Fan-out communication to gather safe zone overlap per element
For each element, e
  if e is safe
    send {e} -> owner(e)

//Gather Sbar per element
element_sbar = map<element, Sbar> //mapping from element to its list of safe parts
For each received message {e}
  element_sbar[e].add(sender)

//send element_sbar maps to all copies of the element
For each element, e
  if e is owned
    for each part, p, that has a copy of e
      send {e, element_sbar[e]} -> p

// Store safe zones of each element on each part
For each received message {e, elm_sbar}
  element_sbar[e] = elm_sbar

// Uniquely identify all Sbars on each part
reverse_sbar_map = map<Sbar, int> //mapping from Sbar to its id (for unique gathering)
sbar_map = map<int, Sbar> //mapping from the id to Sbar
num_sbars = 0
For each element, e
  if (part_map does not have element_sbar[e])
    part_map[element_sbar[e]] = num_sbars
    sbar_map[num_sbars] = element_sbar[e]
    num_sbars = num_sbars + 1
  Tag e with part_map[element_sbar[e]]

delete element_sbar
delete part_map

//Results in an integer tag on each element and one copy of each overlapping safe zone (Sbar)

```
