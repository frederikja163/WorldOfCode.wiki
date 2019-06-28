# Biomes
## Json signature
Biomes are stored in JSON files and are to be found in the root directory of the mod. The biomes have the following json signature:
```json
{
    "Topology": {
      "Amplitude": 5.0,
      "Frequency": 0.01,
      "MinHeight": 1.0
    },
    "Color": {
      "R": 1.0,
      "G": 0.0,
      "B": 0.0,
      "A": 1.0
    },
    "Humidity": {
      "Min": 0.0,
      "Max": 0.5
    },
    "Temperature": {
      "Min": 0.5,
      "Max": 1.0
    }
  }
```
They will be read as an array of biomes, meaning that you have to clamp the file inside square brackets (*[  ]*)

JSON files should be pretty self-explanatory, however, if you are looking at the file and really don't understand what is going on then you should follow this tutorial https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON and then you should understand what is going on.

## Explanation of the signature
* Topology: Topology contains 3 different kinds of values that all vary in use and magnitude, they work together to define the mountains/hills and flatness of the biome.
    * Amplitude: Amplitude is the height of the mountains in a biome
    * Frequency: Is how frequently you are going to encounter hills/mountains in a biome
    * MinHeight: (might be removed in the future) Is the minimum height of a biome, setting this too different in biomes next to each other might cause some weird biome blending
* Color: The color defines the color of the ground within the biome, and uses the RGBA structure (The a value shouldn't be used without knowing what you are doing). You can take a look at https://color.adobe.com/da/create to find some pretty colors for your biomes.
* Humidity: The humidity that this biome is defined by.
* Temperature: The temperature that this biome is defined by.

### Humidity and temperature
Each point on the terrain is given a random humidity and temperature value, depending on the position, made from a simplex noise map. The humidity and temperature of each biome is the definition of what values make each biome, i.e. if a point on the map had a humidity of 0.2 and a temperature of 0.5 and we had a biome that was defined as humidity [0.1-0.5] and temperature [0.1-0.7] this biome is what would appear on said point. It can be a bit hard to wrap your head around at first but you will get used to it.