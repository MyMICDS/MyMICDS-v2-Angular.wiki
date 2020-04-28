Penguin Gang Rise Up! `sudo rise-up`

This guide is for ubuntu and systems that use aptitude.

## Downloading & Installing node, nvm, and Angular

The following commands will install node, nvm and other required packages

```
sudo apt-get install gcc g++ git
```

## Gitting the Repository

Use your preferred Github Client (CLI, Github Desktop, Gitkraken) to download the MyMICDS respositories.

Ensure you have all three repos `MyMICDS-v2-Angular`, `MyMICDS-SDK`, and `MyMICDS-v2` installed to the same folder. Your Hierarchy should look like this:
```
Parent Folder
|-- MyMICDS-v2-Angular
|-- MyMICDS-SDK
|-- MyMICDS-v2
```

## Config Files

Go to `MyMICDS-v2-Angular/src/styles`. Copy the file `_config.example.scss` in the same folder, and rename it to `_config.scss`.

You should now have **both** a `_config.example.scss` file and a `_config.scss` within the `MyMICDS-v2-Angular/src/styles` folder.

## Compiling

Run the following commands in the `MyMICDS-v2-Angular` repository to download packages and compile:
```
$ npm i
$ npm start
```

Using your preferred browser go to `http://localhost:4200`.
