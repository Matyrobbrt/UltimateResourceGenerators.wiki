First of all, we need to know that datapacks containing generators have to be put in `runpath/urg_packs/`. That folder can contain either:
- `.zip` files directly in the `urg_packs` folder;
- sub-folders that have a `pack.mcmeta` file in their root.

# Creating generators
Generators are created from Json files, that are put in `data/modid/urg_generators`, and have the registry name of the modid + the json file name. A generator whose json file is in `data/random_mod/weird_generator.json` will have the registry name of `random_mod:weird_generator`. The structure of generator json files can be found [here](https://github.com/Matyrobbrt/UltimateResourceGenerators/wiki/Generator-JSON-Structure).

**Please note that during the registration of generators, the console will log warnings like `Potentially Dangerous alternative prefix for name, expected. This could be a intended override, but in most cases indicates a broken mod`; in our case, those errors do not indicate anything broken and can be ignored.**