Firstly clean install parent pom:

mvn clean install -f pom-parent.xml

After that  
mvn clean install -f pom.xml

Check dependency tree 
mvn dependency:tree -f pom.xml