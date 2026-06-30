# oracle_pdb_assignment2_26585-2024_Alcia

This assignment focuses on the practical administration of Oracle Multitenant Databases. The main objective was to learn how to create and manage Pluggable Databases (PDBs), administer database users, and become familiar with Oracle Enterprise Manager. Every task was completed individually and documented with supporting screenshots.

# Oracle Working Environment
The practical activities were carried out using Oracle Database 21c Express Edition installed on a Windows operating system.
Tools used during the assignment include:
- SQL DEVELOPER

# Creating and Configuring the Main PDB
A Pluggable Database named **di_pdb_265852024** was successfully created.
After creating the database, it was opened and verified to ensure it was available for use.
Within this PDB, a user called **dianna_plsqlauca_265852024** was created and assigned the password **dianna2307**.
The necessary privileges were granted to allow the user to connect and perform database activities. A successful login confirmed that the account was configured correctly.

# Temporary PDB Administration
A second Pluggable Database named **di_to_delete_pdb_265852024** was created for testing purposes.
Its existence was verified before opening it.
Once the verification was complete, the temporary PDB was removed permanently together with its associated data files.
A final check confirmed that the temporary database no longer existed.

# Oracle Enterprise Manager
Oracle Enterprise Manager was not accessed.

# Difficulties Encountered
During the practical work, a few administrative permission issues were encountered. These were resolved by connecting as the SYS administrator and ensuring that all operations were executed from the correct container.
Another challenge involved establishing a connection with the newly created user. The issue was solved after granting the required privileges and confirming that the correct PDB was active. And couldn`t log in to OEM.

# Academic Integrity Statement
I certify that this report, together with all screenshots and documentation, represents my own practical work. Any external resources consulted have been appropriately acknowledged.
