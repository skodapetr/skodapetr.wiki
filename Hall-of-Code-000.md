# Not needed anymore ...
If you do not need your code, delete it.
It still exists in your versioning system.

```
def create_country_adjectives():
    """
    Helping method, not needed anymore...
    """
    countries = {}
```
[source](https://gitlab.com/gajdusep/spotifygraph/-/blob/master/spotifygraph/apps/graphapp/src/graph_debug.py#L87)

Why is this line there, can it be safely deleted?
Do not keep commented code in your codebase.
```
import './index.css';
import App from './App';
// import * as serviceWorker from './serviceWorker';
```
[source](https://gitlab.com/gajdusep/spotifygraph/-/blob/master/frontend/src/index.tsx#L5)

# Be consistent
If you do something out of ordinary, there should be a reason. 
That may be a good time to use a comment.
Can you tell why this method's name starts with ```_```? 

Hint: It is the only method named like this in the whole file.
```
const _colliding = (start1: number, end1: number, start2: number, end2: number) => {
    return start1 < end2 && start2 < end1;
}
```
[source](https://gitlab.com/gajdusep/spotifygraph/-/blob/master/frontend/src/methods/graph-layout.tsx#L326)

# Comments
Comments should add some value, do not do this:
```
/** Parses cluster edges */
export const parseClusterEdges = (clusterEdgesJsons: ClusterEdgeJSON[]): ClusterEdge[] => {
    return clusterEdgesJsons.map(element => ({ id1: element.id1, id2: element.id2, weight: element.weight })
    )
}
```
[source](https://gitlab.com/gajdusep/spotifygraph/-/blob/master/frontend/src/methods/graph-parsing-methods.tsx#L73)

# Name your variables
Can you tell what is the purpose of the following variable? 
I can't.
```
dict_of_dicts: Dict[str, Dict[str, float]] = {}
```
[source](https://gitlab.com/gajdusep/spotifygraph/-/blob/master/spotifygraph/apps/graphapp/src/edges_creator.py#L31)

# Use your language
Instead of:
```
for i in range(len(artists)):
  for j in range(len(artists)):
    artist1 = artists[I]
    artist2 = artists[j]
```
you can write:
```
for artist1 in artists):
  for artist2 in artists:
```
or even better:
```
from itertools import product
for artists, artist2 in product(artists):
```
[source](https://gitlab.com/gajdusep/spotifygraph/-/blob/master/spotifygraph/apps/graphapp/src/edges_creator.py#L59)


