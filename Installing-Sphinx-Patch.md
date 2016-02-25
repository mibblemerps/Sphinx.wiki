# Installing the Sphinx Client Patch

> **Important:** The process for installing the client patch has changed, therefore this page is out of date. It will be updated soon™.

Sphinx uses a patch to the Realms jar to allow requests to be rerouted to the Sphinx server. Technically you can run Sphinx without the patch, but it requires redirecting `mcoapi.minecraft.net` to the Sphinx server, and installing an SSL certificate that must be installed into the Java trust store. A lot of effort, believe me.

> **Note:** Only the latest version of Minecraft is officially supported.

### Step 1: Download the Patch.

Patch downloads are available [right here](https://github.com/mitchfizz05/Sphinx/tree/master/realmsPatch). You'll most likely want the latest patch, as that's what Sphinx would support.

Obviously if you're installing the Sphinx patch, you'll need a Sphinx server.

Download both the .sha file and the .jar file.

### Step 2: Install the Patch.

Navigate to your `.minecraft` directory, go to `libraries/com/mojang/realms`. Open the folder which matches the patch you downloaded and drop the files in there. The .sha file is used to fool Minecraft into not replacing the file.

If there is a version in the folder higher than the patch version, the latest version of Minecraft may not be supported by Sphinx at this time.

### Done.

Congratulations. If everything went well, Minecraft should connect up with Sphinx.

If it's not working, feel free to [leave an issue](https://github.com/mitchfizz05/Sphinx/issues/new). When making issues, be sure to provide as much information as possible.