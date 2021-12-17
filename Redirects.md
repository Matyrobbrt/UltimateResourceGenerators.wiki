# What is redirecting
Redirecting is a way of forwarding the information of a generator through another one, changing the properties of the first one in order to match the properties of the latter one.

## Redirect files
Redirect files are stored in the `redirects` folder in `urg_packs`, hence why putting packs in `urg_packs/redirects/` won't work, as that foler is reserved. These files are jsons and can have **any** name, as long as they are not in sub-folders.

## Redirecting
In order to redirect a generator, we need to add an object with the name `modid:generator_registry_name` in a redirect file. That object will represent the properties that will be passed in the target generator.

### Example
We have the file `test_redirect.json` in `urg_packs/redirects/`, and we want to modify the `vanilla_urg:diamond_generator` generator, to make it auto-output, and to make it produce sandstone. For that we can put the following lines in the redirect file:
```json5
"vanilla_urg:diamond_generator": {
    "produced_item": "minecraft:sandstone",
    "auto_output": true
    // Overwrite anything you want here!
}
```
As seen in the example, the object with the name `vanilla_urg:diamond_generator` will overwrite the properties for the generator named `vanilla_urg:diamond_generator`.