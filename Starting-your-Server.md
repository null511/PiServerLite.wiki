## Setup Mono
The only special configuration needed to run your .NET application on Linux is to install the Mono Runtime.

```
sudo apt-get install mono-complete
```

## Run Server
Once Mono is installed, simply launch your application using the mono shell. _*note:*_ the `sudo` call used here is to allow http-binding permissions to the application.
```
sudo mono Application.exe
```
