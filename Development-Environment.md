In this page I will write down one of the possible approaches to setting a development environment for the system.

# Installation

1. After having acquired a [Foundry license](https://foundryvtt.com/), install the program locally.
2. Navigate to where Foundry stores the local user data. For Windows users that will be in `C:\Users\$USER\AppData\Local\FoundryVTT\Data\`.
3. From there navigate to the `systems` sub-directory. This is where Foundry downloads each of the systems that it supports through its own package manager.
4. In this directory you will want to clone this repository, the `dev` branch in particular.
5. Before continuing make sure you have a local installation of [node](https://nodejs.org/en) which you will need to run the server locally.

# Development

1. From any open terminal you can launch the server by executing `main.js` on the Foundry installation directory. On Windows this can usually be done by `node "C:/Program Files/Foundry Virtual Tabletop/resources/app/main.js"`
2. Open up your browser and go to `localhost:30000`, or `http://127.0.0.1:30000`. From the launch page verify that you are able to see your Fabula Ultima installation under `Systems`. If it's there navigate back to `Worlds` and create an empty one that you will be using for development. I normally call them `Sandbox`.
3. Launch the world as a game master, verifying you have access to the system compendiums and that the data was loaded correctly.