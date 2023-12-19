# Device Protcols

## CAN 

Uses 2 wires. Connections are typically daisy chained (From Controller to device to device etc.) but star topologies are supported as well. Each device connected has an ID number assigned (CAN ID) that uniquely identifies it on the network and in code. CAN IDs CAN be shared among different types of devices Ex: CAN ID1 can be assigned to a CTR Pigeon 2 and a CANcoder, but you cannot assign ID1 to 2 CANCoders. New devices default to CAN ID 0, and general advice is to leave that CAN ID available to facilitate adding new devices or replacements. At the end of each chain (or fork in a star topology), there needs to be a 120ohm resistor. CTR's PDP has a jumper to provide this functionality built in if it is the last device in the chain, and we tend to use that if it makes sense with the build.

For CTR devices, firmware can be updated and devices can be managed through the use of Phoenix Tuner. CTR also provides a bundle of all firmware available for download for all of their devices. The firmware is generally well labeled, but there are FRC and Non-FRC versions. If you are working on a competition related robot, you MUST use the FRC firmware. On non competition bots, we don't have any constraints on non-FRC firmware, but because we are prone to swapping parts between bots as needed, we try to stick to FRC firmware there as well. Just be aware of the distinction because this can cause issues with non-FRC controllers, such as the HERO Development board we use. A good example of this is CTR's PCM with the HERO development board


## PWM

PWM is a 1 wire signal wire, usually paired with a power and ground wire. This connection is direct to the controller, which has multiple channels that it can output signals on. These are used by older Motor Controllers and other non-CAN devices. Sample devices are older VictorSPX motor controllers and REV Blinken LED controllers. 


## IP and TCP/UDP

Not a robotics specific protocol and well known as the communications protocol for the internet. For FRC robots, the controlling laptop communicates with the RoboRIO over IP. The RoboRIO also communicates with Limelights over IP as well. Each FRC team is given an IP range to use, in the format of 10.TE.AM.X. For example, team 5167 would have all of their IP devices in 10.51.67.X. Limelights generally start at X.11, and the RoboRIO lives at .2. The controlling laptop normally gets an IP address dynamically assigned. I