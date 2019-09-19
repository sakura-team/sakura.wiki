This page is about the Web interface, not including the various modules handling specific features.

# Privileges
A user of the Web Interface can ask for privileges. For now, only two privileges can be delivered: **admin** and **developer**.

The current values of the privileges are displayed in the profile modal, and can take one of the four following values: 
* **granted** (the privilege is already attributed),
* **not allowed** (you cannot ask for such a privilege)
* **ask for** (you can ask for this privilege),
* **in progress** (a demand as been sent, you should wait for approbation). 

From the hub point of view, asking for user info also send a specific attribute called **privileges**, which is a list of pairs [privilege name, value].
