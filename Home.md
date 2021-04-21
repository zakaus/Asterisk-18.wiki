## ### ## **Welcome to the Asterisk-18 wiki!**

Install Asterisk v18 on Ubuntu or Debian 10

Step1: Install Debain 10 or Ubuntu

Step 2: Install the dependencies

apt-get update
apt-get install bison wget openssl libssl-dev libasound2-dev libc6-dev libxml2-dev libsqlite3-dev libnewt-dev libncurses5-dev zlib1g-dev gcc g++ make perl uuid-dev git subversion libjansson-dev unixodbc-dev unixodbc-bin unixodbc autoconf libedit-dev

Step 3: Download the source code
cd /usr/src
wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-18-current.tar.gz
tar -xzvf asterisk-18-current.tar.gz

Step 4: Compile Asterisk
Note: Since Ubuntu 18 or Debian 10, it is not possible anymore to use wildcards on the command cd. So you have to pass the complete name of the Asterisk directory in this lab after decompressing the files using tar. This is a new behaviour of the bash shell. Please change the lab below according to the name of the directory decompressed. It will change when the Asterisk project releases a new version (ex. asterisk-16.1.0, asterisk-16.1.1, asterisk-16.2.0....asterisk-18.3.0)

cd asterisk-18.x.x    < x.x complete_with_the_name_where_asterisk_was_decompressed>
./configure
make && make install && make config && make samples

Step 5: Test if Asterisk is running
asterisk –vvvvvvvvgc

Step 6: Connect Asterisk
asterisk -r
Stop the Asterisk process using:
cli>core stop now

Step 7: To start Asterisk in background use:
asterisk
Or 
service astersik start 

Step 8: To connect to the Asterisk Console running on background use
asterisk -r


