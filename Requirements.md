# Githubnize = Github + Organize

## 1. Terminology

## 2. References

## 3. Functional Requirements

### 3.1 Registration & Authentication

- User shall authenticate with her / his Github profile.
- User shall not create account in the application.

### 3.2 Profile

- User shall access basic information from her / his profile information like:
  - Github account name
  - E-mail used for github
  - Github avatar

### 3.3 Tags

- User shall create / delete / edit tags.
- User shall assign / remove several tags to her / his starred repositories.
- User shall access all starred repositories from default **All Stars** tag.
- User shall access untagged starred repositories from default **Untagged Stars** tag.

### 3.4 Sort

- User shall sort tags. (Ascending / Descending)
- User shall sort the starred repositories with the selected tag. (Ascending / Descending)

### 3.5 Information

- User shall access main information of the repositories via README.md file resides in the directory.
- User shall access information of the repositories:
  - Name
  - Creator
  - Star information
  - Fork Information
- A link to the Github page of the repositories should be available.

### 3.7 Filter (Optional)

- User shall filter the tags with the text entered.
- User shall filter the repositories w/o the selected tag.

## 4. Non-functional Requirements

### 4.1 Tools
- Back-end and application programming interface of the system shall be implemented using Node.js.
- Applications of the system shall be implemented using React.
- Javascript shall be programming language.
- MongoDB shall be used as database management system.
- Travis CI shall be used for continuous integration.

### 4.2 Security

- SSL / TLS should be used. (Optional)

---

- login with the github account
- grouping
- single account
- SSL/TLS connection
- no sensitive data
- managing the tags and individuals