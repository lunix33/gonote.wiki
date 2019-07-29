The current project is made to be able to run under Linux and Windows.

## From binary

Download the latest available version from [this page](https://github.com/lunix33/gonote/releases)

Once downloaded, place the wherever you want the application execute.

Be sure the user executing the application has read/write access to the folder.

### Updating

Simply overwrite the binary file with the latest binary. The notes, users and settings will carry over as long as the application database (`notes.db`) isn't deleted.

## From source

If you have git installed you can get the sources by running the following command where you want to download the sources: `git clone --recursive https://github.com/lunix33/gonote.git`

If you don't have git, then you can download the source as a zip from the [main github page](https://github.com/lunix33/gonote). But by using this method, the frontend files will be missing, therefore you'll need to also download the files from this repository: [ngnote](https://github.com/lunix33/ngnote); and drop the files from the `ngnote-master` folder of the zip in the `/ngnote/` folder of the project

### Requirement

* For the backend
    * [Go compiler](https://golang.org/dl/)
    * [mingw-w64](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/installer/mingw-w64-install.exe/download) - For Windows (Be sure to add the `bin` folder of mingw-w64 to your `PATH` to make gcc available in the commandline.)
    * GCC - For Linux
* For the frontend
    * [NodeJS](https://nodejs.org/en/)

### Scripted installation

To build the project, simply run the `build.sh` script available at the root of the project.
The result of the build will be available in the `build` folder.

### Elbow grease installation

First you'll need to add two environment variable. On Windows you can run the powershell script `set-env.ps1` to add the required variables. On linux you'll need to add the following lines to your `~/.bashrc`.

```
export GOPATH="<PATH TO THE PROJECT ROOT ON YOUR SYSTEM.>"
export CGO_ENABLED=1
```

Then you need to install the dependencies for both the frontend and the backend.
You can do that by running `npm install` from the `/ngnote/` folder and then `go get` from the `/src/gonote/` folder.

You'll need to recompile the sqlite library to enable some features. You need to move into the folder: `/src/github.com/mattn/go-sqlite3/`; and run the following command: `go build --tags "sqlite_foreign_keys sqlite_fts5"`. This command enable full text search and foreign keys in SQLite database.

You need to build the frontend using the command `npx ng build` or `npx ng build --prod` from the `/ngnote/` folder and move the files located in `/ngnote/dist/` in the `/src/gonote/builtin/` folder.

Then run the `go install` command from `/src/gonote` afterward the binary file will be in the `/bin` folder.
