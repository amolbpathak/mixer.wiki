Create multi-module maven project.

1.mvn archetype:generate -DarchetypeGroupId=org.codehaus.mojo.archetypes -DarchetypeArtifactId=pom-root -DarchetypeVersion=RELEASE -DinteractiveMode=false -DgroupId=com.mixer.app -DartifactId=mixer -Dversion=1.0.0-SNAPSHOT

2.cd into your newly created root dir.

3.mvn archetype:generate -DarchetypeGroupId=org.apache.maven.archetypes -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=RELEASE

[Note : for web project use : -DarchetypeArtifactId=maven-archetype-webapp]

4.repeat step 3 for different moudules. 