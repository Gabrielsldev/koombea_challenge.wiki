# Koombea Challenge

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

