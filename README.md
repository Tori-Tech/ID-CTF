# ID Database CTF

## Overview:

There are two parts to this project, a CTF challenge that gives users a chance to explore vulnerabilities and break the application for themselves, and eventually, there will be a "patched" version that uses ZKPs to verify a user's age as opposed to unsafe ID verification. 

The CTF is coded in Python/Flask. It is designed to mimic an age-restricted website, which for the purposes of this challenge, is called "OnlyBlogs". Attempting to log in as an unverified/under 18 user results in an error and forces "ID" verification, which is done simply by pressing a button. The goal of the CTF is to abuse the vulnerabilities within the application, find the flag, and dump the database. It serves as both a fun challenge and a reminder that storing PII (Personally Identifiable Information) in a database is **never** a wise idea, regardless of how secure the database seems to be.

## WARNING:
This is an intentionally vulnerable web app that runs with Flask debug mode enabled on `0.0.0.0`. Only run this on a trusted network.
This project is for **educational and authorized testing purposes only**. The developer does not claim responsibility for any misuse of this application. Don't hack illegally!



## Installation & Setup:

**For Part 1 (the CTF):**

1. Ensure you have XAMPP or LAMPP installed. The script was developed and tested with a MySQL database, although if you feel like cross-platform testing, feel free to do so.
Also note that `app.py` defaults to `user="root"` with a blank password. If your MySQL setup uses a password or a different username, update `DB_BASE_CONFIG` at the top of `app.py` before running. 
2. Run `pip install -r requirements.txt` 
3. Run the `app.py` file. Assuming you did not modify any files after downloading the repository, there will be a seed `seed.json` file that `app.py` will use to create the database, table, and data automatically.
4. Navigate to the webapp (usually `127.0.0.1:5000`). You should see a login page. 

Your credentials are:

First name: ``Test``

Last name: ``User``

This user is not 18+, as you will soon discover. Your mission now is to exploit the application. If you find yourself stuck, refer to this [guide](guide.md), which is kept separate from the root README to prevent accidental spoilers. 



**For Part 2 (the "patched" app):**

 In development. Watch this space for the zero-knowledge proof version where you can complete age verification without exposing PII.
