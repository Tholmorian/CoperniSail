Backend configuration


sudo apt update && sudo apt install -y python3-venv python3-pip

sudo apt update && sudo apt install -y git

git clone https://github.com/Tholmorian/CoperniSail.git


cd ~/CoperniSail
mkdir -p .streamlit
nano .streamlit/secrets.toml
Paste the secrets into the file then ctrl-S ctrl-X
Exclude secrets from Git:
grep -qxF ".streamlit/" ~/CoperniSail/.gitignore || echo ".streamlit/" >> ~/CoperniSail/.gitignore

cd ~/CoperniSail 
sudo apt update && sudo apt install -y 
python3-venv python3-pip python3 -m venv venv 
source venv/bin/activate

pip install --upgrade pip 
pip install -r requirements.txt

python3 BackEnd.py
