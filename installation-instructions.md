
API Installation Guide



Install Ruby,Rails & Sidekiq	2

>notes	2

>Ruby & Rails	2

>commands	2

>Passenger	3

>commands	3

>Sidekiq	3

>commands	3

>Sample/test Application	3

>commands	3

Create Users,Groups, Permissions & SSH Key	4

>notes	4

>Users	4

>commands	4

>Groups	5

>commands	5

>Permissions	5

>commands	5

>SSH Key	5

>commands	5

Install IBM Streams	6

>notes	6

>Install Prerequisites	6

>IBM Streams	6

>commands	6

>setup streamsadmin streams environmental variables	7

>commands	7

>setup global streams environmental variables	7

>commands	7

>test streamsadmin environmental variables	7

Install Git	8

>notes	8

>commands	8

Install darwinStreamsAPI project files	8

>notes	8

>commands	8

MySQL Settings	8

>notes	8

>commands	8

Install Redis	9

>notes	9

>commands	9

Making and Starting IBM Streams Instance	10

>notes	10

>commands	10

Submitting SSH Key to GitHub	11

>notes	11

>commands	11

Modify httpd config file for hosting ruby/rails sites	11

>notes	11

>commands	11



Install Ruby,Rails & Sidekiq

notes

>For this section log in as root

Ruby & Rails

> 

commands

>yum install httpd

>chkconfig httpd on

>service httpd start 

>curl -sSL https://rvm.io/mpapis.asc | gpg2 --import -

>curl -L get.rvm.io | bash -s stable

>source /etc/profile.d/rvm.sh

>rvm requirements

>rvm install 2.1.2

>rvm use 2.1.2 --default

>gem install rails

> 

Passenger

commands

>gem install passenger

>yum install curl-devel httpd-devel

>passenger-install-apache2-module

>nano /etc/httpd/conf/httpd.conf

>-- uncomment NameVirtualHost *:80

>--add to bottom--

>***** copy from display similar to below *****

>LoadModule passenger_module /usr/local/rvm/gems/ruby-2.0.0-p353/gems/passenger-

>4.0.26/buildout/apache2/mod_passenger.so 

>PassengerRoot /usr/local/rvm/gems/ruby-2.0.0-p353/gems/passenger-4.0.26 

>PassengerDefaultRuby /usr/local/rvm/wrappers/ruby-2.0.0-p353/ruby 

>-----

Sidekiq

commands

>gem install sidekiq

>service httpd restart

Sample/test Application

commands

>yum install sqlite-devel

>cd /var/www/html

>rails new helloapp 

>cd helloapp 

>nano Gemfile

>-- add --

>gem 'therubyracer'

>--

>bundle install

>rake db:migrate

>nano /etc/httpd/conf/httpd.conf

>-- uncomment NameVirtualHost *:80

>--add to bottom of file --

>RackEnv development

>

><VirtualHost *:80> 

> ServerName www.yourhost.com 

> # !!! Be sure to point DocumentRoot to 'public'! 

> DocumentRoot /var/www/html/helloapp/public 

> <Directory /var/www/html/helloapp/public> 

> # This relaxes Apache security settings. 

> AllowOverride all 

> # MultiViews must be turned off. 

> Options -MultiViews 

> </Directory> 

></VirtualHost> 

>--

>service httpd restart 

>-- check ip address for test site, if active, your good

> 

Create Users,Groups, Permissions & SSH Key

notes

>For this section log in as root

Users

commands

>adduser deploy

>passwd deploy

>--enter password

>--confirm password

>

>adduser streamsadmin

>passwd streamsadmin

>--enter password

>--confirm password

Groups

commands

>groupadd deployers

>usermod -a -G deployers deploy

>usermod -a -G deployers streamsadmin

> 

Permissions

commands

>visudo

>--add 

>%deployers ALL=(ALL)  ALL

SSH Key

commands

>su deploy

>ssh-keygen -t rsa

>cd ~

>chmod -R 700 ~/.ssh 

>

>on local dev machine as deploy

>--if needed ssh-keygen -f "/home/user/.ssh/known_hosts" -R staging.keywordmeme.com

>

>--ssh-copy-id [-i [identity_file]] [deploy@]machine

>--ssh-copy-id -i /home/user/.ssh/id_rsa deploy@staging.keywordmeme.com

>--local machine ssh staging.keywordmeme.com to test connection, you should not have to enter a password.

Install IBM Streams

notes

>IBM Streams assumes the permissions and rights of the user that installed it.  For this section log in as streamsadmin.

Install Prerequisites

>sudo yum install mysql-devel

>sudo yum install sqlite-devel

>sudo yum install gcc

>sudo yum install

>sudo yum install gcc-c++

>sudo yum install perl-XML-Simple

>sudo  yum install perl-Time-HiRes

IBM Streams

>--if not already logged in as streamsadmin:  

>su streamsadmin

>

>

>

> 

commands

>wget http://www.aimright.net/Darwin/Streams-QuickStart-3.2.1.0-x86_64-el6.tar.gz

>tar -zxvf Streams-QuickStart-3.2.1.0-x86_64-el6.tar.gz

>cd StreamsInstallFiles/

>sudo ./InfoSphereStreamsSetup.bin

>

>ssh-keygen -t dsa

>cd ~/.ssh

>cat id_dsa.pub >> authorized_keys

>chmod 600 *

>chmod go-w ~

> 

setup streamsadmin streams environmental variables

commands

>sudo nano ~/.bashrc

>

>---- add the following lines to the end of the file

>export JAVA_HOME=/opt/ibm/InfoSphereStreams/java

>export PATH=/opt/ibm/InfoSphereStreams/java/bin:$PATH

>export HADOOP_HOME=/opt/ibm/biginsights/IHC

>export BIGINSIGHTS_HOME=/opt/ibm/biginsights

>alias st=streamtool

>source /opt/ibm/InfoSphereStreams/bin/streamsprofile.sh

>if [ -f ~/workspace/darwinstreamsAPI/StreamingAPI/scripts/set_env.sh ]; then

>       . ~/workspace/darwinstreamsAPI/StreamingAPI/scripts/set_env.sh

>fi

setup global streams environmental variables

commands

>sudo nano /etc/bashrc

>Add at the end of the file

>export DAE_ROOT=/home/deploy/apps/streams-processing 

>????export DAE_Local_Store=/home/deploy/apps/streams-processing/DAE_Local_Store 

> 

test streamsadmin environmental variables

>--log out as streamsadmin

>--log back in

>--you should see "InfoSphere Streams environment variables have been set."

>

>--# Check the ssh configuration

>streamtool checkhost --phase1-only --xinstance

>streamtool genkey

Install Git

notes

commands

>cd ~

>sudo yum install git

>sudo rpm -i 'http://pkgs.repoforge.org/rpmforge-release/rpmforge-release-0.5.3-1.el6.rf.x86_64.rpm'

>sudo rpm --import http://apt.sw.be/RPM-GPG-KEY.dag.txt

>sudo nano /etc/yum.repos.d/rpmforge.repo

>--- Edit your rpmforge repository file and change enabled=1 from 0 in [rpmforge-extras] section.

>sudo yum update git

> 

>sudo nano /etc/yum.repos.d/rpmforge.repo

>--- Edit your rpmforge repository file and change enabled=0 from 0 in [rpmforge-extras] section.

Install darwinStreamsAPI project files

notes

>log in as streamsadmin

commands

>cd ~

>mkdir workspace

>cd workspace

>git clone https://github.com/DarwinEcosystem/darwinstreamsAPI.git

MySQL Settings

notes

>login as deploy

commands

>--Reload mysql on sytem reboot

>--Add it to chkconfig

>sudo /sbin/chkconfig --add mysqld

>--Make sure it is in the chkconfig.

>sudo /sbin/chkconfig --list mysqld

>--Set it to autostart

>sudo /sbin/chkconfig mysqld on

>

>sudo /sbin/service mysqld start

>sudo /usr/bin/mysqladmin -u root password '<root password>'  **** change to root password ****

>

>sudo mysql -u root -p

>----within MySQL

>CREATE USER 'deploy'@'localhost' IDENTIFIED BY 'streamer!!';

>GRANT ALL PRIVILEGES ON * . * TO 'deploy'@'localhost';

>quit;

>----

>mysql -u deploy -p

>create database stream_collector_staging;

>create database stream_api_staging;

>quit;

>sudo /sbin/service mysqld restart

> 

Install Redis

notes

>login as deploy

commands

>cd ~

>wget http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm

>wget http://rpms.famillecollet.com/enterprise/remi-release-6.rpm

>sudo rpm -Uvh remi-release-6*.rpm epel-release-6*.rpm

>sudo yum install redis -y

>

>Then to start the server:

>

>sudo service redis start

>And to verify that it is running:

>

>redis-cli ping

>The response should be 'PONG'

>

>To make redis start automatically:

>

>sudo chkconfig --level 2345 redis on

Making and Starting IBM Streams Instance

notes

>login as streamsadmin

commands

>--copy java operators to toolkits/JavaOperators

>cp -a /opt/ibm/InfoSphereStreams/samples/spl/feature/JavaOperators/. /opt/ibm/InfoSphereStreams/toolkits/JavaOperators/

> 

>--Check the ssh configuration

>streamtool checkhost --phase1-only --xinstance

>streamtool mkinstance -i streams --template developer

>streamtool startinstance -i streams

>streamtool geturl -i streams

>

>--record port for access to streams console

>cd /home/streamsadmin/workspace/darwinstreamsAPI/StreamingAPI/scripts

>--update correct api url and local store

>nano set_env.sh 

>

>ssh localhost

>--yes 

>exit

Submitting SSH Key to GitHub

notes

>login as deploy

commands

>su deploy

>cd ~

>cd ~/.ssh

>cat id_rsa.pub

>--copy contents to clipboard "ssh-rsa ....deploy@staging.keywordmeme.com"

>-- in local browser navigate to your github account or a account page

>--click on the setting gear in upper right corner near username

>-- select SSH keys from side menu

>-- click add SSH Key button

>-- add title of server "staging server"

>-- paste SSH key from clipboard

> 

Modify httpd config file for hosting ruby/rails sites

notes

>login as deploy

commands

>sudo nano /etc/httpd/conf/httpd.conf

>

>--uncomment out NameVirtualHost:80 if not done already

>

>--remove prior <virtualHost *:80> section for the helloapp test

>--be sure to remove the RackEnv development also 

>

>

>--add following to bottom of file

>

><VirtualHost *:80>

>      ServerName staging.keywordmeme.com

>      ServerAlias staging.api.keywordmeme.com

>      # !!! Be sure to point DocumentRoot to 'public'!

>      DocumentRoot /home/deploy/apps/streams-api/current/public

>      RailsEnv staging

>      SetEnv SECRET_KEY_BASE c2362a3b146c73ca0fe09c6ed801eb0657270a228e6af8e411$

>      <Directory /home/deploy/apps/streams-api/current/public>

>         # This relaxes Apache security settings.

>         AllowOverride all

>         Allow from all

>         # MultiViews must be turned off.

>         Options -MultiViews

>         # Uncomment this if you're on Apache >= 2.4:

>         #Require all granted

>      </Directory>

>   </VirtualHost>

>

>   <VirtualHost *:80>

>      ServerName staging.collector.keywordmeme.com

>      # !!! Be sure to point DocumentRoot to 'public'!

>      DocumentRoot /home/deploy/apps/streams-collector/current/public

>      RailsEnv staging

>      SetEnv SECRET_KEY_BASE c2362a3b146c73ca0fe09c6dw801eb0657270a228e6af8e411$

>      <Directory /home/deploy/apps/streams-collector/current/public>

>         # This relaxes Apache security settings.

>         AllowOverride all

>         Allow from all

>         # MultiViews must be turned off.

>         Options -MultiViews

>         # Uncomment this if you're on Apache >= 2.4:

>         #Require all granted

>      </Directory>

>   </VirtualHost>

>   

>--

> sudo service httpd restart



