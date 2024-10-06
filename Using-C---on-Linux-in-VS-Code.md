To use C++ in the Ubuntu environment, I am sharing a link that explains the setup process in detail. If you encounter any issues, please let me know by creating an issue in this repository.


### **2. Installing VSCode on Ubuntu**

To set up Visual Studio Code (VSCode) for C++ development on Ubuntu, follow the steps outlined in the official Visual Studio Code documentation.

For a complete guide on configuring C++ on Linux, refer to the following link:  
[Set up C++ Development in VSCode on Linux](https://code.visualstudio.com/docs/cpp/config-linux)

1. **Install VSCode** by following these steps:
    - First, update your system’s package list:
      ```bash
      sudo apt update
      ```
    - Install the required dependencies:
      ```bash
      sudo apt install software-properties-common apt-transport-https wget
      ```
    - Add Microsoft’s GPG key and repository:
      ```bash
      wget -q https://packages.microsoft.com/keys/microsoft.asc -O- | sudo apt-key add -
      sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main"
      ```
    - Install VSCode:
      ```bash
      sudo apt install code
      ```

2. **Install the C++ Extension**:
    - After installing VSCode, open it and install the C/C++ Extension for Microsoft to enable C++ development.

For further details, including debugging and IntelliSense configurations, you can follow the guide provided in the link above.