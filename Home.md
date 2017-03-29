# Home 

## Common questions

**Is it possible use the `Raspberry P0` component in another embedded system (that not is a Raspberry Pi)?**

Unfortunately not.
In order to make development and evolution simple, `Raspberry P0` uses [gpiozero](https://gpiozero.readthedocs.io/en/stable/) to access the _Raspberry Pi_ pins. `Gpiozero` only supports Raspberry Pi.

If you need support for another embedded system, I suggest you take a fork of that project and make the changes.

**No resistors were used between the Raspberry and seven-segment displays. Can this cause any damage?**

**Is it possible to use more (or one) seven-segment displays?**

**Changing the current pedalboard is too slow. Is that so? Is there no way to get this process done any faster?**
