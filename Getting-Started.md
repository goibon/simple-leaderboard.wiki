# Getting Started
This is a quickstart guide to using [Simple Leaderboard](https://github.com/goibon/simple-leaderboard) with [leaderboard-js](https://github.com/goibon/leaderboard-js) as backend.

## Setup
Download and install [MongoDB](https://www.mongodb.com/) and run the mongodb daemon.
Can be done like this using homebrew:

```sh
# Install mongodb
brew install mongodb
# Run the mongodb daemon
mongod
```

Download leaderboard-js and start up the server, optionally setting up environtment variables for which port the server should listen to and the path to the mongodb if it has been configured to use a non-standard port or path.

```sh
# Clone the repo
git clone https://github.com/goibon/leaderboard-js
cd leaderboard-js

# Setting up environment variables is optional and only relevant
# if you wish to use values that differ from these:
export PORT=3000
export MONGDB_PATH="mongodb://localhost:27017/leaderboard"

# Start the server
npm start
```

Download the [latest release](https://github.com/goibon/simple-leaderboard/releases) of Simple Leaderboard and import that package into a Unity3D project.
Open up the demo scene and select the `SimpleLeaderboard` gameobject and input the url to your server in the `Base Url` property. This can be set to `localhost:3000` if you are running the server on the same machine. Insert `/scores` into the `Path` property and you should be ready. In the end it should look something like this:

![SimpleLeaderboard Inspector](https://github.com/goibon/simple-leaderboard/blob/master/SimpleLeaderboardInspector.png)

## Usage
Now play the scene and you should be able to send some leaderboard entries by entering a name and a score and clicking the post button.
If you click the get button you should see a leaderboard with all of the entries you have submitted.
You can also navigate to `localhost:3000` in your browser to see the entries.

## Next steps
Now have a look at the code in `demo.cs` to see examples of how to use the `Leaderboard` class to send requests and handling responses.

If you have any questions or issues please feel free to open issues in the relevant repository, [leaderboard-js](https://github.com/goibon/leaderboard-js) [Simple Leaderboard](https://github.com/goibon/simple-leaderboard), or catch me on twitter [@goibon](https://twitter.com/goibon)
