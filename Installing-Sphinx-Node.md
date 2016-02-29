Sphinx uses a Node.js application to run the actual Minecraft servers.

At this time, only one node is supported, though in future it may be possible to add more.

### Step 1: Clone the repository.

Unless you've already done so, run `git clone https://github.com/mitchfizz05/Sphinx.git` to clone the codebase.

### Step 2: Run NPM.

This requires you have *npm* installed. It's installed by default with Node.js on Windows, although on Linux it must be installed separately with `apt-get install npm` (or similar, depending on your package manager).

Once npm is installed, within the *Sphinx-Node* directory, run `npm install` to install the dependencies.

### Step 3: Add Minecraft Server Jars.

Head over to [minecraft.net](https://minecraft.net/download) to download the Minecraft server software. This must be placed in the `jars` directory. Keep the default filename.

### Step 4: Configuration.

In the *Sphinx-Node* directory, there is a `.env.example` file. Copy this and name it `.env`. Modify this however you see fit.

### Step 5: Run.

Simply run `node sphinx.js` or `nodejs sphinx.js`.

### Done.

Sphinx Node is now installed. Upon running it should automatically contact Sphinx Server and request all the open Realms and start them as a server.