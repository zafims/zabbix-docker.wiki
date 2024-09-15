--- Deploy the Stack with Portainer ---
1. Access Portainer and navigate to the “Stacks” section 
2. select “Add stack”. 
3. Upload your .yml and .env file
3.  “Deploy the stack”.

Zabbix Agent:
Version 1 (Basic Configuration)
Zabbix agent installed without additional privileges.
Limited to network-level checks and basic system metrics; cannot monitor detailed Docker metrics or other containers’ internals.
Offers the highest level of security due to lack of elevated access.

Version 2 (Docker Socket Access)
Zabbix agent within a container has access to the Docker socket.
Enables monitoring of Docker daemon and containers, providing detailed insights into container statuses, resource usage, and more.
Increased security risk due to elevated access. Needs careful security measures to mitigate potential vulnerabilities.

Version 3 (Host Filesystem and /var/run Access)
Zabbix agent within a container has access to the host’s entire filesystem and /var/run.
Allows for comprehensive monitoring of the host system and Docker environment, including detailed system and Docker metrics.
High security risk because of privileged access. Requires strict security control and monitoring to safeguard the system.



http://<your-servers-ip>:8080
You can log in the first time using the default Admin user.
Username: Admin
Password: zabbix