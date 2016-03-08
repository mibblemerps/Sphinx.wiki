# Installing the Sphinx Client Patch

Sphinx uses a patch to the Realms jar to allow requests to be rerouted to the Sphinx server. Technically you can run Sphinx without the patch, but it requires redirecting `mcoapi.minecraft.net` to the Sphinx server, and installing an SSL certificate that must be installed into the Java trust store. A lot of effort, believe me.

> **Note:** Only the latest version of Minecraft is officially supported.

---

## Method 1 - Installer

The installer is the easiest way to go and will work in most cases. An installer does exist for both Windows and Linux, though the Linux installer is somewhat buggy and may or may not work.

### Step 1: Download and Run the Installer

On Linux, simply enter into a command line...

`curl https://raw.githubusercontent.com/mitchfizz05/Sphinx/master/Sphinx-Patch/Installer/1.9/Linux/install.sh | bash`, which will download and install the patch all in one go.

Go to the [installer downloads page](https://github.com/mitchfizz05/Sphinx/tree/master/Sphinx-Patch/Installer), find the version that fits with your Minecraft version, and download the .bat file.

Run the installer. It should download the Sphinx version file and install it. If the installer fails, you might need to try method 2, and perhaps leave a [bug report](https://github.com/mitchfizz05/Sphinx/issues/new).

### Step 2: Create a Profile

Start up your Minecraft launcher and select any profile you wish to use the Sphinx patch. You can also create a new one specifically for Sphinx if you wish.

Under version selection, select "release 1.9-Sphinx". Start your game and you should have the client patch installed.

---

## Method 2 - Manually.

If you don't use Windows or the installer didn't work for you, follow these steps...

## Step 1: Download the Sphinx JSON file.

Head over to [this page](https://github.com/mitchfizz05/Sphinx/tree/master/Sphinx-Patch/patches) and download the json file corresponding to your Minecraft version. If your Minecraft version is not listed, we probably don't support that version yet.

## Step 2: Setup the version directory.

Head to your Minecraft directory (on Windows it's `%appdata%\.minecraft`), and navigate to the `versions` directory. Make a copy of the directory named after the version of Minecraft the Sphinx json file is for. Call the new directory *\<minecraft version\>-Sphinx*, example: `1.9-Sphinx`.

Then go into the directory and rename the `.jar` file to *\<minecraft version\>-Sphinx.jar*.

Finally, place the Sphinx json file in the directory.

## Step 3: Create a profile.

*Refer to Step 2 of using the installer.*

---

## Done.

Congratulations. If everything went well, Minecraft should connect up with Sphinx.

To connect with your local Sphinx Server, press the following key combination on the Realms screen: `9 8 7 4 5 6`. This will enter local mode, and the text "LOCAL" should appear over the Minecraft Realms logo. Then exit the Realms screen and reopen it, you are now connected to your local Sphinx server. Pressing key combination again will switch back to the production Sphinx server.

Pressing `9 8 7 1 2 3` will enter STAGE mode, which in the patch points to the official Mojang Realms server.

If it's not working, feel free to [leave an issue](https://github.com/mitchfizz05/Sphinx/issues/new). When making issues, be sure to provide as much information as possible.