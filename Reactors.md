Reactors are a way to [Generate Energy](https://github.com/iamkingclutch3/Guildcraft-SkyBlock/wiki/Electric-Machines) fast and efficiently.  
There are currently two types of Reactors. Both of these require to be surrounded by water next to the reactor. Below and above are not necessary.  

## Reactor Access Port
The Reactor Access Port can be found in the [Cargo Management](https://github.com/iamkingclutch3/Guildcraft-SkyBlock/wiki/Cargo-Management) category.  
It has to be placed exactly 3 blocks above the reactor and it can be used to interact with the Reactor from the outside.  
This provides an easy way to add Fuel/Coolant or take some of the byproduct.

## Reactor Types
| Type                 | Power          | Buffer | Fuel                                | Cooling                  | Side Effects                 |
| :------------------  | :------------: | :----: | ----------------------------------- | ------------------------ | ---------------------------- |
| Nuclear Reactor      | 500 J/Sf Tick  |  1.0x  | Neptunium, Uranium, Boosted Uranium | Reactor Coolant Cells    | N/A                          |
| Nether Star Reactor  | 40 J/Sf Tick   |  3.0x  | Nether Stars                        | Nether Ice Coolant Cells | Nearby Entities get Withered |

## Coolant Cells
Coolant lasts for 25 seconds no matter the type (normal or Nether Ice). Here is a table with the required amount of coolant per piece of fuel:
| Fuel            | Duration    | Coolant type | Coolant amount |
| --------------- | ----------- | ------------ | -------------- |
| Uranium         | 20m (1200s) | Normal       | 48             |
| Neptunium       | 10m (600s)  | Normal       | 24             |
| Boosted Uranium | 25m (1500s) | Normal       | 60             |
| Nether Star     | 30m (1800s) | Nether Ice   | 72             |

## Example Setup
![Reactor Setup](https://raw.githubusercontent.com/iamkingclutch3/Guildcraft-SkyBlock/master/images/reactor.png)  
In the center you see the Reactor, surrounded by water. Three blocks above you can see the Reactor Access Port.

**Note:** The glass blocks are entirely there for decoration (and to keep the water from spilling), they're not necessary for the setup. 

![Reactor Gui](https://raw.githubusercontent.com/iamkingclutch3/Guildcraft-SkyBlock/master/images/reactor_gui.png)
This is an example of how the reactor GUI should look like if you want to start it. 

**Note:** You don't need to have a full stack of fuel or coolant for it to start working, but its recommended to have a good amount of coolants in the reactor to avoid a explosion. You can also store the fuel and coolant in the Access Port and the reactor will take it from there automatically.