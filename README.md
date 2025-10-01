# Password Leak Checker 

This project is a simple Python script that checks whether your passwords have been exposed in known data breaches using the [Have I Been Pwned "Pwned Passwords" API](https://haveibeenpwned.com/Passwords).

It uses a secure method that only shares the **first 5 characters** of your password’s SHA-1 hash with the API, so your full password is never exposed.

---

##  Features
-  Check multiple passwords at once from the command line  
-  Uses the **Have I Been Pwned API** to search billions of breached passwords  
-  Keeps your password safe by implementing the **k-Anonymity model**  
-  Informs you if your password has ever been leaked and how many times  

---

##  Requirements
- Python **3.7+**  
- Dependencies listed in `requirements.txt`  

- Install dependencies with:  
```bash
    pip install -r requirements.txt
```
# Usage

Run the script from the command line with one or more passwords:

```bash 
python check_passwords.py yourpassword123 anotherPass! MySecurePassword
```

Example output:

```bash
yourpassword123 was found 123456 times... you should probably change your password!
anotherPass! was found 57 times... you should probably change your password!
MySecurePassword was NOT found. Carry on!
```