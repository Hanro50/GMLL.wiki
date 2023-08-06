(WIP!)
GMLL has a built-in modpack api it uses to install mod-packs. It also contains basic support for curseforge modpacks. GMLL cannot automatically get forge at this stage. This means that a version of the forge installer will either need to be provided (curse forge) or included at the time of GMLL packing up a modpack in it's own format. 

Here "https://www.hanro50.net.za/test" will be used as an example. In production, this should be your own domain and not mine. 

# Basic usage 
Using GMLLs built in api includes doing the following. Customizing an instance with all the custom configs, worlds, resourcepacks and metadata your modpack will need. Then call the pack function. 
```ts
function pack(config: InstancePackConfig);

//Example 
instance.pack({
    /**The main domain and sub-domain you'll be hosting your files on*/
    baseDownloadLink: "https://https://www.hanro50.net.za/test, 
    /**The directory the packed up instance should be located in*/
    outputDir: new Dir(".wrapped file"),
    /**The name of your modpack */
    modpackName: "My amazing modpack",
    /**The path to your forge installer jar */
    forgeInstallerPath: new Dir("forge","forge-installer-1.14.2.jar"),
    /**Should the misc.zip archive be trimmed by avoiding normally unnecessary files */
    trimMisc: true //I'd advice to keep this on. It stops things like options.txt being serialized. 
})

```

You then need to upload the files so that they're available at "https://www.hanro50.net.za/test" (Or what your chosen <domain> ends up being). In such a way that "https://www.hanro50.net.za/test/.meta/api.json" (or <domain>/.meta/api.json) is resolvable. 

If done then you can simply call 
```ts 
await (new Instance({name:"My awesome modpack"}).import("https://www.hanro50.net.za/test/","gmll")
```
to install the given modpack. GMLL will do integrity checks on the installed mods to insure they have not been tampered with before each launch. Simply updating the files hosted at your domain will make gmll do a partial upgrade.  

# Curse modpacks (ALPHA)
Warning! At this stage it is recommended to stick with fabric based modpacks. The integrity checking feature highlighted above does not work with curse modpacks. GMLL also does not know the name of a mod before said mod is downloaded. It will analyze the given mods after downloading them and figure out what names they should have from there.    
```ts 
await (new Instance({name:"My awesome modpack"}).import("https://www.hanro50.net.za/test/fabric-modpack-test.zip","curseforge").
```
The link in this case leading to the modpack zip for fabric. 

# Advance 

