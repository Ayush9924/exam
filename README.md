# Secure Exam Authenticator

A secure authentication system designed to verify whether a student is the authorized candidate for an examination.
The system helps prevent impersonation during exams by validating the identity of students before they are allowed to appear for the test.

## Overview

Secure Exam Authenticator is a web-based system that ensures only verified candidates can take an exam.
It allows exam authorities and supervisors to authenticate students using identity verification before granting exam access.

This project aims to improve examination integrity by reducing the chances of impersonation and unauthorized access.

## Features

* Student identity verification before exam entry
* Role-based access control for administrators and supervisors
* Secure authentication process
* Real-time validation of candidates
* Easy-to-use web interface
* Designed for examination centers

## System Roles

**Admin**

* Manage exam records
* Monitor authentication activity
* Manage supervisors

**Exam Center Supervisor**

* Verify student identity
* Approve or reject authentication

**Student**

* Provide identification for verification
* Get validated before appearing for the exam

## Tech Stack

* **Frontend:** HTML, Tailwind CSS, JavaScript
* **Backend:** PHP
* **Database:** MySQL
* **Authentication Integration:** Aadhaar Bridge API (UIDAI)

## How It Works

1. Student arrives at the exam center.
2. Supervisor opens the authentication system.
3. Student identity is verified using Aadhaar authentication.
4. The system validates whether the candidate is authorized for the exam.
5. If verified, the student is allowed to appear for the exam.

## Use Case

This system can be used by educational institutions and exam authorities to ensure that the correct candidate appears for examinations, reducing the risk of impersonation.

## Future Improvements

* Biometric authentication support
* Face recognition verification
* Mobile app integration for supervisors
* Real-time exam monitoring dashboard

## Author

**Kumar Ayush**
Computer Science Student | Web Developer
