### System Requirements
- 2+ GB RAM
- 16 GB Disk
- Ubuntu 14.04 Server

# To install

### Setup script  
Includes two prompts for Username and Tomcat Servlet size.

From setup directory:  

- ``` sudo ./setup_ubuntu14.sh ```  

- ``` sudo ./deploy_ubuntu14.sh ```

Please allow 2 or 3 minutes for the server to start

After, the server should be available on port 80

# Setup.sh

_Broad overview of Strategyblocks Setup_

### Prompts
- Permissions assigned from given Username
- Tomcat Servlet size configured in MB

### Necessary Packages
- Wkhtml
- Zip
- GeoLiteCity data

### Postgres Setup
- Create user "postgres"
- Create database "strategy_blocks"
- Load included schema

### JRuby/Java setup
- Linux Java 7 included in zip
- Install and set path variables

### Tomcat Setup
- Tomcat 6 
- JAVA_OPTS set in /etc/init.d/tomcat6 for memory size
- Open AJP port 8009 for Apache/Tomcat communication

### Apache2
- Apache 2.4
- Virtual host config: /etc/apache2/sites-available/strategy_blocks.conf

# Separate scripts 
We currently have Monit and Crontab scripts. They are used internally to monitor the system status and perform backups. These can be provided upon request. 

