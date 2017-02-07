# Development

After you clone this project you can use syntax highlight editor that you prefer, like kate, atom, kwrite and others, and test using the *launch.sh* script.

## Configuring QT Creator

Simple steps to configuring your QtCreator IDE:

1. Open plasma-simpleMonitor project and select Desktop Qt version that you have installed on your system.
1. Switch to Projects mode
    1. On **Build Settings**:
        1. Remove all possible build configurations
        1. Remove all Build and Clean Steps for prevent problems
        ![Build Settings](https://raw.githubusercontent.com/wiki/dhabyx/plasma-simpleMonitor/images/build-settings.png)
    1. On Run Settings
        1. Add *Custom Executable* configuration to **Run Configuration**.
        ![Custom Executable](https://raw.githubusercontent.com/wiki/dhabyx/plasma-simpleMonitor/images/custom-exec.png)
        1. Configure these settings:
            1. Executable: *plasmoidviewer*
            1. Command line arguments: *-f planar -a plasmoid/*
            1. Working directory: *%{sourceDir}*
        1. Remove **plasma-simpleMonitor** from **Run Configurtion**
        ![Run Settings](https://raw.githubusercontent.com/wiki/dhabyx/plasma-simpleMonitor/images/run-settings.png)
1. Enjoy!
