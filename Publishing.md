# Checklist for publishing a new version of the API
**Note:** this page is intended to be used by maintainers.

0. Make sure to be working on the `dev` branch!
1. Update every `<version>` tag in `pom.xml` files using the command
```
mvn org.codehaus.mojo:versions-maven-plugin:2.16.1:set -DgenerateBackupPoms=false -DprocessAllModules=true -DnewVersion=X.X.X
```
4. Update `Versions#API_VERSION` in `NMS/Common` module
5. Update the version in the `README` file
6. Open terminal in main folder and try to compile with `mvn clean package -U`. At the end of compilation, make sure that every module's version has been updated to the new one.
7. Push to GitHub (commit named `Update version to X.X.X`)
8. Wait for Jenkins to finish building
9. Open pull request from `dev` to `main` (with `Update to X.X.X` as title and the changelog as comment)  
   Template:
```text
* Updated version to X.X.X
* Updated to Minecraft 1.X.X
* Updated CommandAPI to X.X.X
* Changelog
* Changelog by @user
```
10. Merge pull request (remember to keep the changelog as comment)
11. Wait for Jenkins to finish building
12. On GitHub desktop:
    1. Checkout the `main` branch
    2. Pull
    3. Open the `History` tab
    4. Right-click the last commit and press `Create Tag...`
    5. Call the tag as the version to publish (i.e. `X.X.X`)
    6. Push
    7. Checkout the `dev` branch
    8. Merge the `main` branch into `dev` USING THE GUI
    9. Push
13. Checkout the `main` branch
14. Open terminal in main folder and deploy to maven repo using: `mvn clean deploy -U`
15. Checkout the `dev` branch. This avoids making further changes on the `main` branch by mistake!

### Files and Site
1. Download the plugin build from Jenkins (make sure to be downloading from the `main` branch)
2. Upload it to any directory
3. Run `publish-files add <the-plugin-file>` and copy the semi-link from the returned URL (`https://frengor.com/files/SEMI-LINK-HERE`)
4. Open site folder and go inside `SITE-MAIN-FOLDER/UltimateAdvancementAPI/`
5. Edit `versions` file and put here the semi-link from before (with the new version)
6. Edit the `changelogs` file  
   Template:
```json
    "vX.X.X": [
        "Changelog here",
        "Changelog here (by User)",


        "Next line is an empty line",
        "",


        "This is a sub-list",
        [ "Sublist title:",
            "Changelog here",
            "Changelog here (by User)",
        ],
    ],
```
7. Check the changelog and **try to download** the file: <https://frengor.com/UltimateAdvancementAPI>

### Javadoc
1. Open site folder and go to `SITE-MAIN-FOLDER/javadocs/UltimateAdvancementAPI/`
2. Create a folder called as the version to publish (i.e. `X.X.X`)
3. Do `cp -r ./build-server/main/* X.X.X/`

### Wiki
1. Open <https://github.com/frengor/UltimateAdvancementAPI/wiki>
2. Update the old version in every maven snippet  
   Known pages where the update is to be done:
   * [Start Guide](https://github.com/frengor/UltimateAdvancementAPI/wiki/Start-Guide)
   * [Shadeable Version](https://github.com/frengor/UltimateAdvancementAPI/wiki/Shadeable-Version)
3. If configuration changed, then the [Configuration](https://github.com/frengor/UltimateAdvancementAPI/wiki/Configuration) page should be adjusted

### SpigotMC
1. Update the version in the maven snippet in the main page
2. Update the remaining parts of the main page (remember the title)
3. Update the resource  
   **Remember to use the file downloaded from <https://jenkins.frengor.com/job/UltimateAdvancementAPI/job/main/>**  
   BB-Code changelog template:
```
[COLOR=#808080][B]Release X.X.X:[/B][/COLOR]
[LIST]
[*]Changelog here
[*]Changelog here (by @User)
[/LIST]
```

### Modrinth
1. Update the version in the maven snippet in the main page
2. Update the remaining parts of the main page
3. Update the resource  
   **Remember to use the file downloaded from <https://jenkins.frengor.com/job/UltimateAdvancementAPI/job/main/>**  
   Select the loaders: *Bukkit, Spigot, Paper*  
   Select all the supported versions  
   Markdown template:
```
* Changelog here
* Changelog here (by [User](https://github.com/user))
```

### Discord
1. Post a message in the `announcements` channel   
   Message template:
```
**X.X.X Update**
Download it:
*Spigot:* https://www.spigotmc.org/resources/95585/
*Modrinth:* https://modrinth.com/plugin/ultimateadvancementapi/version/X.X.X

> **Changelog:**
> * Changelog here
> * Changelog here (by @User)
> * Sublist title:
>   * Changelog here
>   * Changelog here (by @User)
||@UltimateAdvancementAPI||
```