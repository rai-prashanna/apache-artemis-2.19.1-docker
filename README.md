To enable JDBC-store

* make changes to /var/lib/artemis-instance/etc/broker.xml

* add mysql connector to /var/lib/artemis-instance/lib/

artemis-jms-client:2.19.1 is supported for JDK 8 application

  996  use-maven-399
  997  ./prepare-docker.sh --from-local-dist --local-dist-path ../artemis-distribution/target/apache-artemis-2.18.0-bin/apache-artemis-2.18.0
  998  brew install tree
  999  clear
 1000  ./prepare-docker.sh --from-local-dist --local-dist-path ../artemis-distribution/target/apache-artemis-2.18.0-bin/apache-artemis-2.18.0
 1001  docker run --detach --name mycontainer -p 61616:61616 -p 8161:8161 --rm apache/artemis
 1002  docker run --detach --name mycontainer -p 61616:61616 -p 8161:8161 --rm apache/artemis
 1003  docker run --detach --name mycontainer -p 61616:61616 -p 8161:8161 --rm apache/artemis
 1004  docker network create my-network
 1005  docker run --detach --name mycontainer -p 61616:61616 -p 8161:8161 --network my-network --rm apache/artemis
 1006  docker run --detach --name mycontainer -p 61616:61616 -p 8161:8161 --network my-network --rm apache/artemis
 1007  docker network inspect my-network\n

 curl -O https://repo1.maven.org/maven2/com/mysql/mysql-connector-j/9.6.0/mysql-connector-j-9.6.0.jar