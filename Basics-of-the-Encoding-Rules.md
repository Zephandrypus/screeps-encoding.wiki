# Encoding Properties

There are two methods for encoding the properties of an object, each with their own pros and cons.

Method one is to encode each property independently with their own bits. The advantage is that if you only need to read or write certain properties, you can access those properties on the bit level. To get the size of an object encoded using this method, you get the log<sub>2</sub> of the number of possibilities for each property, rounded up, then sum them all together. A `RoomPosition` encoded using this method takes 26 bits, and a pair of coordinates takes 12 bits.

Method two is to encode the properties as the total number of possibilities for that object. The advantages are that it can be much more compact - and thus compare equality much quicker - depending on how much rounding the above method would do. The disadvantage is that the individual bits are meaningless, and the entire object must be decoded to read or write any information. To get the size of an object encoded using this method, you multiply together the number of possibilities for all the properties, except for the last one which you add. Then you get the log<sub>2</sub>, rounded up. A `RoomPosition` encoded using this method takes 20 bits, and a pair of coordinates takes 7 bits.

# IDs

Game object ids are encoded as 12 bytes. Every other encoded object that is unique and persistently stored also has an id encoded at a variable length. The first four bytes of every game object id is the timestamp in Unix time. This means that the first digit of every game object id is going to be at least 5, meaning that `Memory` can differentiate between the ids of game objects and our objects based on the first byte. The rest of the bits are [prime real estate](https://github.com/Zephandrypus/screeps-encoding/blob/main/objects/ids.md) for us.