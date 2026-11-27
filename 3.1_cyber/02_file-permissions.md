# Understanding File Permissions

## Task 1 --- Create a File

Run:

    touch secret.txt
    ls -l secret.txt

### Screenshot

<img width="1198" height="1600" alt="image" src="https://github.com/user-attachments/assets/f2912a4b-1a78-4680-913b-e4e258f8ea08" />


### Questions

1.  Who owns the file?
2.
3.  Answer=The file secret.txt is owned by the user team14. The file also belongs to the group team14, as shown by the ls -l output:

4.  
5.  What are the default permissions?

6.  Answer=he default permissions of secret.txt are rwxr-xr-- (754).

Owner (team14): rwx (read, write, execute)
Group (team14): r-x (read, execute)
Others: r-- (read only)

Numeric form: 754.

### Reflection


------------------------------------------------------------------------

## Task 2 --- Restrict File Permissions

Run:

    chmod 600 secret.txt
    ls -l secret.txt

### Screenshot
<img width="1600" height="1198" alt="image" src="https://github.com/user-attachments/assets/77b6bbe6-fad0-42e4-9df3-2d226715f2ce" />


### Questions

1.  Who can read the file now?

2.  Answer=
3.  Everyone can read the file. The owner (team14), members of the group (team14), and all other users on the system have read permission.

Because the permissions are 777 (rwxrwxrwx), all users can read, write, and execute secret.txt.

4.  Who cannot access it?

5.  Answer=
6.  No one is denied access to the file. All users on the system can read, write, and execute secret.txt.

Therefore, there are no users who cannot access the file while it has permission 777.


------------------------------------------------------------------------

## Task 3 --- Open Permissions (Security Risk)

Run:

    chmod 777 secret.txt
    ls -l secret.txt

### Screenshot

<img width="1600" height="1198" alt="image" src="https://github.com/user-attachments/assets/a1dc99c2-2c66-437b-8da1-851fcf4c84a8" />


### Questions

1.  Who can access the file now?
2.   Answer=
3.   Everyone can access the file now Because the permissions are 777 (rwxrwxrwx), all users can read, write, and execute secret.txt.

4.   
5.  Why might this configuration be dangerous?
6.  Answer= The permission setting 777 (rwxrwxrwx) is dangerous because it gives all users on the system full access to the file. Any user can read, modify, delete, or execute the file without restrictions. If the file contains sensitive information or executable code, a malicious user could alter its contents, insert harmful code, or delete important data. This increases the risk of unauthorized access, data breaches, and system compromise.

For security reasons, files should be given only the permissions necessary for their intended use, following the principle of least privilege.

