# Pre-installation
1. Flash SD ([steps](https://github.com/willward20/WHAM/wiki/Flash-SD-Card-with-Raspberry-Pi-OS))
1. [Config static IP address](https://github.com/willward20/WHAM/wiki/Config-Static-IP-Address) 
1. Fork the WHAM repository to your GitHub 
1. SSH into the Pi from the laptop 
1. Clone the forked repository 
1. cd into the repository 
1. Install the requirement by running `pip install -r requirement.txt `
1. Install Miniforge on the raspberry pi. Follow the steps under [section 1](https://github.com/willward20/WHAM/wiki/Setup-Conda-Environment#1-install-miniforge). 
1. Create and install the virtual environment for running the autopilot by using the cmd: `conda env create -n myenv --file environment.yml` 

# Collecting data (On Raspberry Pi)
## Connect controller 
1. Turn on the controller and put in pairing mode ( Hold down PS button and Share button on controller until short bursts light up on controller)
1. run the following cmd on the pi: `bluetoothctl `
1. Run the following command under the bluetoothctl functionality 
* `scan on `
* `connect YOUR_CONTROLLER_MAC_ADDRESS`
* When connection successful, `exit`
## To collect data:
1. Make sure the virtual environment is not activated
1. run `python train_and_deploy/collect_data.py`
1. Press on the button X on the controller to start/stop recording data
1. Collect data 
1. click on ctrl+c to stop the code 

## Transfer Data from the rpi to a computer 
`rsync -rv USERNAME@IP_ADDRESS:~/REPOSITORY_NAME/train_and_deploy/data/DATA_FOLDER_NAME PATH_ON_THE_COMPUTER`

# Train (On host machine)
1. Open the train.py script 
1. Change the Folder name on line 113 in the script 
1. Run the script 

## Transfer Model to RPi 
`rsync -rv /REPOSITORY_PATH/train_and_deploy/TRAINED_DATA_NAME.pth USERNAME@IP_ADDRESS:~/REPOSITORY_NAME/train_and_deploy/models/`

# Run autopilot (On Raspberry Pi)
1. Change the name of the model in the autopilot file
1. Activate the virtual environment by running: `mamba activate my env`
1. Run the autopilot `python train_and_deploy/autopilot.py`.



