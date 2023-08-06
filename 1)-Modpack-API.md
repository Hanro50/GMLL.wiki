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
GMLL's native modpack api extends the version json file. Here is the full version JSON type file for context. Do not be scared, we'll be stripping it down to the parts we are interested in in just a second. 
```ts
/**
 * The general format of a version.json file.
 * Do note that GMLL adds extensions to this interface to allow some of GMLL's more complex features to function. 
 */
export interface VersionJson {
    arguments?: {
        "game": LaunchArguments
        "jvm": LaunchArguments
    },
    assetIndex: Artifact,
    assets: string,
    downloads: {
        client: Artifact,
        client_mappings?: Artifact,
        server?: Artifact,
        server_mappings?: Artifact,
        windows_server?: Artifact
    },
    logging?: {
        client: {
            argument: string,
            file: Artifact,
            type: "log4j2-xml"
        }
    },
    javaVersion?: {
        component: MCRuntimeVal,
        majorVersion: number
    },
    complianceLevel: string
    id: string,
    libraries: [Library],
    mainClass: string,
    minecraftArguments?: string,
    minimumLauncherVersion: number,
    releaseTime: string,
    time: string,
    type: MCVersionType,
    synced?: boolean,
    inheritsFrom?: string,
    /**
     * The low level information GMLL's modpack api uses to download a set modpack
     */
    instance?: {
        /**
         * Determines how long to wait before restarting the download. 
         * Lower = better for many smaller files. Higher is better for fewer larger files.
         * Formula restart_Multiplier x 15 seconds = amount of time before assuming crash.
         * Timer is reset every time GMLL downloads and saves a file successfully 
         * 
         * @deprecated No longer used by the new downloader
         */
        restart_Multiplier?: number,
        /**
         * The files that need to be download for a set instance
         */
        files: DownloadableFile[];
        /**
         * Assets to inject into any instance made with this version file.
         */
        assets: Partial<AssetIndex>;
        /**
         * Custom meta data. Here to be used by launcher developers, GMLL won't interact with this!
         * Usefull for providing more info about a modpack
         */
        // eslint-disable-next-line @typescript-eslint/no-explicit-any
        meta: any;
        /**
         * Used to locate the forge installer
         */
        forge?: { installer: string[] };
    }
}
```
Below is the all you need for GMLL to download and install your given modpack. This can merely just be a version.json you drop into your versions folder. Something like this "<Base Path>/versions/<modpack name>/<modpack name>.json". For example,".minecraft/versions/myCoolModPack/myCoolModPack.json". You can the launch it via specifying the "<modpack name>" as the version field when creating an instance. 
<br>For example:
```js
var int = new gmll.Instance({version:"myCoolModPack"})
```
Continue reading to get a breakdown of each field.
```ts
{
    inheritsFrom: string,
    /**
     * The low level information GMLL's modpack api uses to download a set modpack
     */
    instance: {
        /**
         * The files that need to be download for a set instance
         */
        files: DownloadableFile[];
        /**
         * Assets to inject into any instance made with this version file.
         */
        assets: Partial<AssetIndex>;
        /**
         * Custom meta data. Here to be used by launcher developers, GMLL won't interact with this!
         * Usefull for providing more info about a modpack
         */
        // eslint-disable-next-line @typescript-eslint/no-explicit-any
        meta: any;
        /**
         * Used to locate the forge installer
         */
        forge?: { installer: string[] };
    }
}
```
inheritsFrom => This field specifies the version of minecraft your modpack pulls from. For example if you want to use a version of fabric, you can simply specify "legacy-fabric-loader-0.14.22-1.4.7" to use a legacy version of fabric for version 1.4.7. This field essentially fills in the other missing fields in your version json. 

instance => The low level modpack data GMLL uses for it's modpack api.  

instance.files => The file download gmll should execute. These are all done relatively to your instance folder. However bear in mind that gmll generates some symlinks to other folders in your instance folder. What does this mean? Well it means if you tell the downloader to put a file in say "libraries/za/net/hanro50/dummy/0.1v/dummy-0.1v.jar" then it will save that file to the shared library folder all your instances use. Keep in mind that the those files are checked after the modpack downloader has wrapped up installing a set modpack.  

The full structure of the "DownloadableFile" class is this 
```ts 
export interface DownloadableFile {
    name: string, //Name of the file e.g dummy.jar
    path: string[], //The path to the file e.g. ["libraries","za","net","hanro50,"dummy","0.1v"]
    url: string, //The download URL for the file. For example "https://github.com/Hanro50/dummy/releases/download/0.1v/dummy-0.1v.jar"
    key: string, //The key, used internally to identify the file when downloading it. "Cool dummy lib 3.2"
    chk: { //Only one of the below properties is required. If both are available then both will be checked. 
        sha1?: string | string[], //A range of potential checksums, usefull if it isn't consistent for some reason.  
        size?: number // The size of the jar file
    },
    unzip?: {//If the files should be unzipped somewhere within the instance folder. Usefull for bundling little files together
        file: string[],//The directory the files should be extracted to. 
        exclude?: string[]//The names of files within the zip that should be ignored. 
    },
    noRetry?: true, //Should the downloader just continue if a set file fails to download?
    dynamic?: boolean //Should the file be skipped, even if the checksum is incorrect, usefull for world files. 
}
```
