# Koombea Challenge
[GitHub Repository](https://github.com/Gabrielsldev/koombea_challenge)

### Developed by Gabriel Sobreira Lopes
---
### The goal of the challenge is to build a Django app that can receive CSV file inputs, process the data according to validation rules and save the data to the database.

The information display to the user needs to follow the pattern bellow:

| Name          | Date of Birth | Phone         | Address       | Credit Card   | Franchise     | Email         |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
|     ....      |     ....      |     ....      |     ....      |     ....      |     ....      |     ....      |
|     ....      |     ....      |     ....      |     ....      |     ....      |     ....      |     ....      |

## Requirements:

- User **registers** with **username**, **email** and **password**.
- User **logs in** with **email** and **password**.
- The columns of the CSV file do not need to be the same as the desired output above. Thus **the user needs to select which column in the CSV** file is the intended column **in the table to be saved in the database.**
- The data needs to be cleaned and **validated** accordingly with the task instructions before being saved in the database.
- User can see a **summary** with all the contacts imported.
- The user has access to a **log**.
- The **status** of each file is need to be shown.
---
# Implementation

### The application was done with **Django**.
- **Pandas** was used to handle the CSV files and the validations, along side with some **regular expressions**.
- Python's **Requests** was used to access an API to find out the credit card's franchise.
- The library **validate-email** was used for e-mail validation and **django-cryptography** for encrypting credit cards numbers.
---

# Instructions

1. Clone the repository with `git clone git@github.com:Gabrielsldev/koombea_challenge.git` (using SSH)
2. Create a virtual environment with `python3 -m venv .venv`
3. Install the necessary libraries with `pip install -r requirements.txt`
> **IMPORTANT:** The library **django-cryptography** hasn't been updated for Django 4.0, so additional configuration is needed:
>
> 1. In file **koombea_challenge/.venv/lib/python3.8/site-packages/django_cryptography/fields.py**, change **line 7** to:
>
> `from django.utils.translation import gettext_lazy as _`
>
> 2. In file **koombea_challenge/.venv/lib/python3.8/site-packages/django_cryptography/core/signing.py**, change **line 18** to:
>
> `from django.utils.encoding import force_bytes, force_str`
>
> and **line 127** to
>
> `return force_str(value)`
4. Make the migrations with `python manage.py makemigrations`
5. Run the migrations with `python manage.py migrate`



