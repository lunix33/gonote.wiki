## Binary 

Simply run the binary file you've downloaded or built.

Once the application tells you it's listening open a web browser and navigate to the address written in the terminal.

By default the application should be listening to this address: [localhost:8080](http://localhost:8080/) (It can be changed from the administrator application setting page)

## Development

The backend can be run using the `go run main.go` command from the `/src/gonote` folder.
But if you don't place the frontend files into the `/src/gonote/builtin` folder inside the project you'll get an error when you'll try to access the application, therefore you have two solutions for the frontend.

* You can build the frontend using the command `npx ng build` or `npx ng build --prod` from the `/ngnote/` folder and move the files located in `/ngnote/dist/` in the `/src/gonote/builtin/` folder. OR
* You can run the frontend on a different port using `npx ng serve` then access the application frontend using the address indicated in the terminal. The frontend won't be able to access the backend until you add one value into the application local storage. You'll need to add the following:
	* Key: `api`
	* Value: address to your backend, by default it should be the following: `http://localhost:8080`.
	
	If you don't know how to manually add values to Local Storage you should look on the internet it should be fairly easy to find... Google is your friend.
