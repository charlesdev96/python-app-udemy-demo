# python-app-udemy-demo

# one-time: make sure venv support is installed
sudo apt install python3-full python3-venv

# create the venv inside the project
cd ~/udemy/python-app-udemy-demo
python3 -m venv .venv

# activate it (needed in each new terminal)
source .venv/bin/activate

# now pip works
pip install -r requirements.txt

# build the image
docker build -t python-app:v1 .