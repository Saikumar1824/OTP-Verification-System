🧾 OTP Verification System using Python
🎯 Objective

A secure and simple Python-based system that authenticates users by sending a One-Time Password (OTP) to their email for verification.

📘 Project Overview

This project simulates a real-world OTP-based email verification system.
It demonstrates how to securely send and validate an OTP to ensure that the user’s email is legitimate.

🔑 Key Features

✅ Randomly generates a 6-digit OTP

📧 Sends OTP securely via Email using SMTP

🔐 Verifies OTP entered by user

⚙️ Includes error handling and a retry mechanism

🧰 Technologies & Tools Used
Tool / Library	Purpose
Python	Core programming language
SMTP (Simple Mail Transfer Protocol)	Email transmission
SSL (Secure Sockets Layer)	Secures email communication
Regex	Validates email format
EmailMessage	Structures email content
⚙️ Functional Modules
1️⃣ OTP Generation

Generates a secure 6-digit random OTP

Ensures uniqueness and unpredictability

2️⃣ Email Validation

Checks if the email follows correct syntax using Regex

Prevents sending OTPs to invalid email addresses

3️⃣ Email Sending

Connects to Gmail SMTP server via SSL

Sends the OTP message to the user’s verified email

4️⃣ OTP Verification

Prompts the user to enter the received OTP

Compares user input with the generated OTP

Allows 3 attempts for OTP entry

🔄 Workflow Process

User enters email address

System validates the email format

System generates a 6-digit OTP

OTP is securely sent via email

User enters OTP in console

System verifies OTP and grants/denies access

⚠️ Error Handling
Error Type	Description
Invalid Email	Prompts user to enter valid email
Email Sending Failure	Catches server or authentication issues
Wrong OTP	Allows 3 retries before blocking
SSL/Connection Error	Displays fallback or retry message
🔒 Security Measures

OTP is short-lived and can be used only once

SSL encryption secures email transmission

Email credentials are stored in .env file (not hardcoded)

Sensitive data (like OTPs) are not displayed in logs or console

🧪 Testing Scenarios
Test Case	Expected Result
Valid email & correct OTP	✅ Access Granted
Valid email & wrong OTP	❌ Access Denied
Invalid email format	⚠️ Format Error
Failed email delivery	🔁 Retry or Error message
🚀 Future Improvements

Build a GUI Interface using Tkinter or PyQt

Add SMS-based OTP for multi-channel verification

Encrypt credentials using environment variables

Include logging & tracking for OTP attempts

Add unit testing for reliability and scalability

🧩 Project Summary

Simulates real-world email OTP authentication

Emphasizes security, automation, and user experience

Demonstrates practical use of Python + Email systems

Follows best practices for authentication workflows

🙌 Thank You

Author: Saikumar Manda
📧 Email: saikumarmanda098@gmail.com
