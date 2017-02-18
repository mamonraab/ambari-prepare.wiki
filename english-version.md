# ambari-prepare



check the video to full hands on install hadoop and ambari
https://www.youtube.com/playlist?list=PLsu_bT2-wUK7YQz-SpD7XYvam3jDlpNu0

these py script will do the fellow

1- setup your eth device and set static ip and change host name

2- will install these pkg
wget curl openssl openssh tar zip scp java-1.8.0-openjdk java-1.8.0-openjdk-devl ntp deltarpm gcc perl
http://public-repo-1.hortonworks.com/ambari/centos6/2.x/updates/2.4.2.0/ambari.repo

than you should do the fallwoing :- 
1- make all node see each other by host name not only ip
you can sure that from /etc/hosts
nano /etc/hosts

2- in  main node the ambari server node do these cmd 

yum -y install ambari-server
ambari-server setup
ambari-server start

chkconfig  ambari-server 

in agent node do
yum -y install ambari-agent
ambari-agent start
nano /etc/ambari-agent/conf/ambari-agent.ini

[server]

hostname=your.ambari.server.hostname

url_port=8440

secured_url_port=8441

 
ambari-agent start

The agent registers with the Server on start. 


Note:- these script built to simple the installtion of ambari server for local enviroment
so even if you use its in  real enviroment delet its after instlation   why ? just for security reason

also i will keep its update to fix any  ambari installtion issue so  once you need help just email me and
i will help you
you can found me on 
https://www.linkedin.com/in/mamon-rasool-88aa4a40/