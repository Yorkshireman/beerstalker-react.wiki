Create a `.env` file in the root folder of the project and add the environment variable names to it, matching those in the `.env.example` file. Get the values of those variables from a Collaborator. Do NOT commit these values to the repo somehow!

Be on the same node version as stated in the `.nvmrc` file in the root folder.

## Installing dependencies
`package-lock` file is committed in the root folder, and `yarn.lock` in the client folder. Try doing `npm install` in the root folder and then running `yarn install` from inside the `/client` folder (you might have to install `yarn` on your machine).

## Running local server
`npm run start`
