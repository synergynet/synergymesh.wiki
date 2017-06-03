SynergyMesh at its core is a project that uses TypeScript to produce JavaScript to work with its web resources. This allows developers to use whatever approach to development they wish.

## Adding a New App
As the most likely common development with SynergyMesh is to be the creation of new apps the process has been made as simple as possible:
1. Decide on a new shorthand name for your app. 
2. Copy ```apps/template``` to ```apps/<new_app_shorthand_name>``` (Note: Your new folder name should be in [snake_case](https://en.wikipedia.org/wiki/Snake_case))
3. Rename all files in the newly copied folder to replace ```template``` with the shorthand name in [snake_case](https://en.wikipedia.org/wiki/Snake_case).
4. Run a find and replace on the folder to replace instances of ```Template``` with your new shorthand name in [PascalCase](https://en.wikipedia.org/wiki/PascalCase) and ```template``` with the shorthand name in [snake_case](https://en.wikipedia.org/wiki/Snake_case).
5. Start adding to the class instantiated by the ```bootstrap.js``` in your new folder.

## Using Eclipse
For those who wish to use Eclipse the set up process is fairly simple because this is the IDE the SynergyMesh project was original built with so all the project settings are already included in the source code.

You can use whichever version of Eclipse you wish, though one with the JavaScript Development Tools installed is recommended (this can be added to most distributions of Eclipse through the 'Add new software' menu option under 'Help').

You'll need a TypeScript tool for Eclipse, Plantir Technologies' [eclipse-typescript plugin](https://github.com/palantir/eclipse-typescript) is recommended.

Once Eclipse is set up you can simply import the SynergyMesh project into Eclipse and begin development.

#### Optional Eclipse Plug-ins:

- [TSLint for Eclipse](https://github.com/palantir/eclipse-tslint) helps keep your TypeScript tidy and inline with the code elsewhere in the project.

- JSHint for Eclipse helps keeps whatever JavaScript you need to write tidy and is available through the IDE's marketplace.

## Builds

There is a build folder containing batch files for each of the main operating systems. When run these batch files will create an instance of SynergyMesh using the current code in the ```output``` folder which has only the required files for running on a server - all the un-required development aids (typescript files, JS mappings, git settings, etc) are removed. 