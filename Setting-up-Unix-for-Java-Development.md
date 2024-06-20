# Setting Up Unix for Java Development

Depending on whether you are using a Windows or Mac machine, choose ONE of the following set-ups:

- [Setup for Windows (using Scoop)](#setup-for-windows)
- [Setup for Mac (using Homebrew)](#setup-for-mac)

Then test your setup with `jshell`:

- [Test Setup Using JShell](#test-setup-using-jshell)

## Setup for Windows (using Scoop)

### Step 1: Search Powershell

- Hit <kbd>⊞ Win</kbd> to open the Start menu, type `PowerShell` and press Enter.

### Step 2: Install the Scoop package manager for Windows

[Scoop](https://scoop.sh/) is a command-line software manager for Windows.

Run the following commands in the PowerShell window one at a time:

```PowerShell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

```PowerShell
irm get.scoop.sh | iex
```

To ensure that each command is entered correctly, you may

- copy the command above by selecting it and then hitting <kbd>Ctrl</kbd> + <kbd>C</kbd>  
- go to the PowerShell window and paste the command above by hitting <kbd>Ctrl</kbd> + <kbd>V</kbd> . Press enter to run the command.

### Step 3: Install Unix Tools and Editor

Install the `busybox` windows binary for the set of common Unix tools.
Run the following command in the PowerShell window: 

```PowerShell
scoop install busybox
```
Install either the `vim` or `micro` editor. The latter is more user friendly.

Assuming you are installing `micro`, run the following command in the PowerShell window: 

```PowerShell
scoop install micro
```

### Step 4: Install openjdk21

Run the following commands in the PowerShell window one at a time:

```PowerShell
scoop bucket add java
scoop install openjdk21
```

After all installation is completed, hit <kbd>⊞ Win</kbd> to open the Start menu, type `bash` and press enter.

To open a File Explorer Window that points to the current directory, enter the following command in the bash window:

```
explorer.exe .
```

Note the trailing dot at the end.
This will be useful when you select your program for submission to
[CodeCrunch](https://codecrunch.comp.nus.edu.sg) later.

## Setup for Mac (using Homebrew)

Since the macOS is a Unix-based operating system, there is no setup required.

To access the Unix command line interface, hit <kbd>F4</kbd> to access LaunchPad, and type `Terminal` followed by  <kbd>enter</kbd> .

### Step 1: Install Command Line Development Tool

Run the following command within Terminal to install a set of command-line tools used for software development in macOS.

```Bash
xcode-select --install
```

### Step 2: Install Homebrew

[Homebrew](https://brew.sh/) is a command-line software manager for macOS.

If you have not installed Homebrew before, paste the following into your shell to install it.

```Bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

### Step 3: Install openjdk

Run the following command in Terminal:

```
brew install openjdk@21
```

If the above does not work, then most likely you have a newer Mac
machine.  In this case, run the following commands instead:

```
/opt/homebrew/bin/brew shellenv
brew install openjdk@21
```

To open a Finder Window that points to the current directory, enter the following command in Terminal:


```
open .
```

Note the trailing dot at the end.
This will be useful when you select your program for submission to
[CodeCrunch](https://codecrunch.comp.nus.edu.sg) later.

## Test Setup Using JShell

In your Unix environment (`msys` or WSL2) for Windows, or `Terminal` for MacOS, type `jshell`
at the Unix prompt (denoted as `$` below):

```
$ jshell
|  Welcome to JShell -- Version 21.0.2
|  For an introduction type: /help intro

jshell>
```
Enter `1 + 1` at the `jshell>` prompt.  It should return `2`.

```
$ jshell
|  Welcome to JShell -- Version 21.0.2
|  For an introduction type: /help intro

jshell> 1 + 1
$1 ==> 2

jshell>
```

Now type `/exit` to quit `jshell`:

```
$ jshell
|  Welcome to JShell -- Version 21.0.2
|  For an introduction type: /help intro

jshell> 1 + 1
$1 ==> 2

jshell> /exit
|  Goodbye

```

Here's a tip: if you are interested in the list of JShell commands, you can type `/help` at the `jshell>` prompt.
