# Installing the Sphinx Server

Currently, there is no simple installer for Sphinx, as it is not ready for production use.

### Step 1: Clone the repository.

Simply run:
`git clone https://github.com/mitchfizz05/Sphinx.git`

### Step 2: Run Composer.

If you don't already have Composer, [you'll need it](https://getcomposer.org/download/). It's a very simple graphical install for Windows or a few commands for *nix.

With Composer installed, run `composer install` in the Sphinx directory. This will install dependencies and create the autoloader.

> **Note:** If you ever get weird class not found errors, try running `composer dumpautoload`.

### Step 3: Setting up the Database

In the Sphinx root directory, copy the `.env.example` file and call it `.env`. On Windows, this will require use of the command line. Feel free to open the file and modify any settings you feel relevant.

If you are using SQLite, you'll need to create a blank file under `storage/app/database.sqlite`.

Then run `php artisan migrate` to run the database migrations and initialise the database.

### Step 4: Running Sphinx

Sphinx is capable of running with the PHP integrated server.

Simply run `php -S 127.0.0.1:80 handler.php` in the Sphinx directory to start the server.

You can of course also run Sphinx in a proper Apache server, though nginx is untested and may not work out the box.

> **Note:** If the webserver is not working, ensure something is not using the port. Skype can block up port 80, in which case, close Skype, or go to *Skype Options > Advanced > Connection* and disable "*Use port 80 and 443 for incoming connections*".

### Done.

Congratulations, Sphinx should be running. To test, try accessing `http://localhost/mco/available`, you should see `true`, with nothing else.

Perhaps now you should go install the [[client patch|Installing-Sphinx-Patch]].