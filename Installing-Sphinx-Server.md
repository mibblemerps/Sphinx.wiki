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

If you are using SQLite, **you'll need to create a blank file** under `storage/app/database.sqlite`. If you do not you'll get an error!

Then run `php artisan migrate` to run the database migrations and initialise the database.

### Step 4: Running Sphinx

Sphinx can be run with the Laravel integrated server. The stock integrated PHP server is no longer supported.

Simply run `php artisan serve --host 127.0.0.1 --port 8080` in the Sphinx directory to start the server.

You can of course also run Sphinx in a proper Apache or nginx server.

### Done.

Congratulations, Sphinx should be running. To test, try accessing `http://localost:8080`, you should be redirected to the Sphinx Dashboard login page.

The default username is `admin` and password is `password`.

Perhaps now you should go install the [[client patch|Installing-Sphinx-Patch]].