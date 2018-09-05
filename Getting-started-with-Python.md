- Python is an interpreted, object-oriented, high-level programming language with dynamic semantics. 
- Its high-level built in data structures, combined with dynamic typing and dynamic binding, make it very attractive for Rapid Application Development.
- Python's simple, easy to learn syntax emphasizes readability and therefore reduces the cost of program maintenance. 
- Python supports modules and packages, which encourages program modularity and code reuse. 
- Since there is no compilation step, the edit-test-debug cycle is incredibly fast.

# Python Installation

## Install Python using Anaconda on Windows
- Download the latest version of Anaconda from [here](https://www.anaconda.com/download/#windows). Go to download folder and run the downloaded file by double clicking on it, Leave all the settings as default and follow on screen instructions to install the Anaconda, You may skip the installation of VS Code at the end.
- If the installation of Anaconda is successful, Congratulation you have successfully installed the Python and Jupyter notebook on windows.
- Run Anaconda prompt (Type Anaconda in search box/start menu) and type **python – –version** on Anaconda prompt to check the version of the python installed.
- Open Jupyter notebook and start playing with Python. You can also program in python using any other editor like PyCharm, Spyder, VS Code, Sublime Text, notepad etc.
### Which libraries are already installed ??
To see the list of packages/libraries which are already installed with anaconda you can run any of the below command in Anaconda prompt

- **pip freeze**
- **conda list**

You will see that cython, numpy, scipy, pandas, scikit-learn, matplotlib, pillow,  etc. already installed.

### Install other libraries (through anaconda prompt)
Upgrade pip(optional): python -m pip install – – upgrade pip

- KERAS: **pip install keras**
- TENSOR FLOW: **pip install tensorflow**
- OPEN-CV: **pip install opencv-python**

## Install python on Linux(Ubuntu)

Following steps are required to install Python on Ubuntu OS using Anaconda.
Note: You should have Ubuntu OS installed already.

- Step 1: Download the latest version of anaconda from the Anaconda [website](https://www.anaconda.com/download/#download)  in Downloads folder
- Step 2: Open Terminal(Alt-Ctrl-T) and run the commands, change the file name accordingly to downloaded file if required
-- **cd Downloads**
-- **bash Anaconda3-5.1.0-Linux-x86_64.sh**
- Step 3: Press enter to read and accept the license agrement by entering “yes” at the end
- Step 4: Accept the default installation location
- Step 5: Enter "yes" when prompted: “Do you wish the installer to prepend the Anaconda<2 or 3> install location to PATH in your /home/<user>/.bashrc ?
- Step 6: The installer describes Microsoft VS Code and asks if you would like to install VS Code. enter “no”
- Step 7: Close terminal and re-open the terminal and enter **anaconda-navigator** to check everything is working fine. If Navigator opens, you have successfully installed Python
- Step 8: Enter python3 to check the version of the python installed

Note: Anaconda Navigator contains Jupyter Notebook and the Spyder IDE. Jupyter Notebook is one of the most widely used IDE for Python, To open the jupyter notebook just enter **jupyter notebook** and press enter at the terminal.

