## Introduction
To ensure a healthy growth and maturation of any particular project, it is very very important to ensure that everyone involved is able to submit their best work which will be understandable, maintainable and extendable.

Thus, it is of utmost importance that every developer involved in the project follow a certain set of guidelines that make the project a success.

## Development Environment
### Operating system
It is expected that a Linux based OS will be used by the developers for the development of the OS. Lubuntu 16.04 LTS was the distro used to initialize this project. Any other development environment is currently not allowed (as we don't know whether a pull request submitted by a developer using Windows/Mac will work on Linux with 100% guarantee).

Lubuntu 16.04 LTS was selected due to it being a LTS version, having Ubuntu as it's underlying distro and using LXDE for it's desktop environment. The LTS support is obviously necessary to ensure that we can work on the project for a long time without needing to make any distro upgrade. If the LTS version is stable, we should try to use it for as long as possible. The Ubuntu based distro was selected for it being very easy for others to install and use. The LXDE based desktop environment was selected to ensure that the system resources required for the development machine remains very low.

After doing a comparison between Windows 10 and Lubuntu 16.04 LTS, it was found out that Windows 10 uses around 1.5 GB - 2.0 GB of RAM while in idle mode; however Lubuntu 16.04 LTS only used 250 MB - 610 MB of RAM while in idle mode.

Due to the significant reduction of system resource requirement in the Lubuntu distro, it was deemed suitable.

**If a developer has another preferred distro setup then they may use it as per their preference.**


But, it is recommended to be careful because as per our own experience of trying to do cross platform development, we have faced some serious issues which polluted the github repository. One of such pollution was when we tried to develop a certain code in Linux then pushed it to github, someone else pulled it to their Windows machine and used an improper IDE which converted the LF line ending set in Linux to CRLF line ending. This is a serious issue as it polluted the repo and prevented git diff from working at all.

Thus, it is expected that the submitted code doesn't pollute the repo and should run correctly on the Lubuntu distro.

Best course of action is to use a single distro with similar configuration to prevent unwanted repo pollution.

### Text editor / IDE
There is no restriction on which text editor or IDE can be used by the developers.

The developer is free to choose whichever text editor/IDE that is comfortable to him/her.

However it is expected the code submitted must follow the _Code Submission Guidelines_ (coming soon).

If you would like our recommendation, then we would recommend to use either Vim or Emacs or Spacemacs.

Using a proper text editor / IDE will make it easier for the developer to contribute their best work.



