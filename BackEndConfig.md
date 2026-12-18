# Backend configuration

## Install python 
sudo apt update && sudo apt install -y python3-venv python3-pip

## Install Git
sudo apt update && sudo apt install -y git

## Add swap memory for roaring_landmask
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
free -h

## Create Git folder
git clone https://github.com/Tholmorian/CoperniSail.git

## Update Git folder
cd ~/CoperniSail
pwd
git pull
git status
source venv/bin/activate

## Create secret file
cd ~/CoperniSail
mkdir -p .streamlit
nano .streamlit/secrets.toml
Paste the secrets into the file then ctrl-S ctrl-X
Exclude secrets from Git:
grep -qxF ".streamlit/" ~/CoperniSail/.gitignore || echo ".streamlit/" >> ~/CoperniSail/.gitignore

## Activate Python environment
cd ~/CoperniSail 
sudo apt update && sudo apt install -y python3-venv python3-pip python3 -m venv venv 
source venv/bin/activate

## Install libraries
pip install --upgrade pip 
pip install -r requirements.txt

## Run script
python3 BackEnd.py

## Program script every 5min 
whoami
crontab -e
*/5 * * * * /home/gosseye_thierry/CoperniSail/venv/bin/python /home/gosseye_thierry/CoperniSail/BackEnd.py >> /home/gosseye_thierry/CoperniSail/cron.log 2>&1

save and exit

check execution:
crontab -l
tail -f ~/CoperniSail/cron.log
grep CRON /var/log/syslog
