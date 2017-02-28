**********Welcome to the -Installing-and-running-ONOS wiki!**********
Installing ONOS is not that hard but it needs a clear guideline.

1# Make sure you have enough space in your hard disk before installing ONOS because you might get an error. At least allocate 20GB for the virtual machine where ONOS is going to be installed on. On the webiste, they stated that "minimum requirements should be satisfied:2 core CPU, 2 GB RAM, 10 GB hdd, 1 NIC (any speed)"

2# We need two packages git & curl if you don't have them already: 
sudo apt-get install curl 
sudo apt-get install git 


3#Clone ONOS (after -b parameter is the version you would like to get. You can view them here (https://wiki.onosproject.org/display/ONOS/Downloads)):
git clone https://gerrit.onosproject.org/onos -b 1.9.0-rc2


4#After cloning ONOS, navigate to the onos/tool/dev folder and then open bash_profile to make sure which version of Karaf and Maven you should get. You would them in the code. 

5#After that download Karaf and Maven into downalod folder:
cd Downlaods
wget https://archive.apache.org/dist/karaf/3.0.8/apache-karaf-3.0.8-src.tar.gz
wget http://archive.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
cd 

6#Make a folder and name it Applicaitons to extract Karaf and Maven there:
mkdir Applications
cd Downlaods
tar -zxvf apache-karaf-3.0.8-src.tar.gz -C ../Applications/
tar -zxvf apache-maven-3.3.9-bin.tar.gz -C ../Applications/
cd 

7#Downlaod Java (make sure you use the one mentioned in the bash_profile file)
sudo apt-get install software-properties-common -y
sudo add-apt-repository ppa:webupd8team/java -y
sudo apt-get install oracle-java8-installer oracle-java8-set-default -y  --->(It will ask you to acknowledge the license; do so when prompted)

8#Add this line (. ~/onos/tools/dev/bash_profile) at the end of the .bashrc file:
gedit ~/.bashrc 

9#Source the file using the following command:
. ~/.bashrc 
#Or using source command

10#After this, you should be able to see the path for each one of java home, karaf, maven and onos root is set up. Check this by using the following command:
env | grep JAVA_HOME
env | grep KARAF
env | grep MAVEN
env | grep ONOS_ROOT
#If you are not able to see the path, go to the /onos/tools/dev folder and run the following command:
bash bash_profile

11#Now you are ready to build the onos systesm. Go to onos and run the following command which takes time to build onos:
mvn clean install

#Once it finished, you would see similar to this output if it was successful:
#[INFO] BUILD SUCCESS
#[INFO] ------------------------------------------------------------------------
#[INFO] Total time: 25:07 min
#[INFO] Finished at: 2017-02-28T11:26:00+10:00
#[INFO] Final Memory: 439M/1049M

12# Now, you are ready to use onos 
