# IDs

Game object ids are encoded as 12 bytes. Every other encoded object that is unique and persistently stored also has an id encoded at a variable length. The first four bytes of every game object id is the timestamp in Unix time. This means that the first digit of every game object id is going to be at least 5, meaning that `Memory` can differentiate between the ids of game objects and our objects based on the first byte. The rest of the bits are [prime real estate](https://github.com/Zephandrypus/screeps-encoding/blob/main/objects/ids.md) for us.

