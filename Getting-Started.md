# Creating jagger test-suite with **Maven**

Go to the folder, where you would like to save your jagger test-suite, and launch next command -

`mvn archetype:generate -DarchetypeGroupId=com.griddynamics.jagger -DarchetypeArtifactId=jagger-suite-archetype -DarchetypeVersion=1.1.3-rc2 -DarchetypeRepository=https://nexus.griddynamics.net/nexus/content/repositories/jagger-releases/`

Maven will ask you to enter groupId, artifactId, version and package name. 
**Note** - use a name of artifact, that not equals 'jagger-suite-archetype'. Use a name of package, that start with letter, and contains only letters, numbers and character '_'.  