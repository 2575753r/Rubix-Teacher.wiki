Backend - Flask
In another terminal, cd into the 'flaskBackend' directory with the projects root and
setup the backend Flask environment

cd ../Rubiks-Teacher/flaskBackend
Create a virtual environement
On macOS/Linux

python3 -m venv venv
On Windows

python -m venv venv
Activate it within the terminal
On macOS/Linux

source venv/bin/activate
On Windows

venv\Scripts\activate
Now install requirements

pip install -r requirements.txt
After successfull installation, run the flask server using
flask run