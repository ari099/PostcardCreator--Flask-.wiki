# Welcome to the PostcardCreator wiki!

This is an implementation of "Postcard Creator" in Flask (awesome Python microframework) currently still in development.

## How it works:
1. Run 'app.py' when you download and extract the project (if you don't want to clone it)
   * Make sure to set the SMTP server settings in this file before you run the project. This will allow you to send emails with the new postcard.
2. Go to a browser and type 'https://localhost/5000' (the port number might be different on your machine. The url should show in a console window when you run the project)
3. You upload a photo
4. On the postcards page, create the new postcard
5. Send your new postcard

## Requirements
To run this project you need make sure to download and install pip and Python 3
* To install pip, go [here](https://pip.pypa.io/en/stable/installing/)
* To install Python 3, go [here](https://www.python.org/downloads/)

Once those are installed, make sure you run the following commands on your command line:

* pip install flask
* pip install Werkzeug
* pip install flask-WTF
* pip install flask-mail
* pip install Pillow