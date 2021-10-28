# Installing on Windows (work in progress)
## Requirements
* Gnomoria 1.0 
* * Steam version: https://store.steampowered.com/app/224500/Gnomoria/
* * GoG version: https://www.gog.com/game/gnomoria
* Python 3.2+
* * Install it from here: https://www.python.org/downloads/
* .NET Framework 4.0 or newer
* * It might already be installed on your Windows, if not find it here: https://dotnet.microsoft.com/download/visual-studio-sdks
* Microsoft IL Disassembler
* * The page (https://docs.microsoft.com/en-us/dotnet/framework/tools/ilasm-exe-il-assembler) says, it comes with Visual Studio so you probably need to install that, for example: https://visualstudio.microsoft.com/vs/community/

## Note: About Steam version vs GoG version
There are no differences between the version, except the location. As such, Gnoll does not really care which version you are running, as long as it can find the .exe.

## First step: Getting the code

You can get the Gnoll code basically in 2 ways:
* Clone the repository. This assumes you have 'git' installed and can use it
* * From command line run: git clone https://github.com/Nefaro/gnoll.git
* * You can also use any other method that results in the same outcome
* The repository (or rather one branch) can also be downloaded as a .zip file.
* * The download option is under the "Code" button, in the repository view, as the last option

## Second step: Building the SDK
This step will build the Gnoll SDK. The result will be a modified .exe, with bunch of hooks into the game. Those hooks are used to call the modloader's code.

* Open a terminal/command prompt and navigate to the Gnoll source code folder
* * Windows start -> type "cmd" + enter
* Execute the modkit python script
* * ... (to be continued)
 

# Installing on not-Windows
I'm sorry, but I don't know if there is any equivalent way to achieve that all on *nix or Mac.
If you know and if it works, then I would gladly write it down here. 