Here is a small description how to upgrade to a new snapshot version after a new release have been made.

In this example we will upgrade from the parent version(persistence-api) '3.28.0' to the new snapshot version '3.29.0-SNAPSHOT'. The current version of the user-data project is '3.11.0' and will be upgraded to the new snapshot version  will be '3.12.0-SNAPSHOT'. 

For changing the parent version we change this only on the parent user-data project 
from:
```
...
	<parent>
		<groupId>de.alpharogroup</groupId>
		<artifactId>persistence-api</artifactId>
		<version>3.28.0</version>
		<relativePath />
	</parent>

	<artifactId>user-data</artifactId>
	<version>3.11.0</version>
...
```
to:

```
...
	<parent>
		<groupId>de.alpharogroup</groupId>
		<artifactId>persistence-api</artifactId>
		<version>3.29.0-SNAPSHOT</version>
		<relativePath />
	</parent>

	<artifactId>user-data</artifactId>
	<version>3.12.0-SNAPSHOT</version>
...
```
What now is missing is the change of the snapshot version in every module project from the user-data project.

From current version:
```
...
	<parent>
		<groupId>de.alpharogroup</groupId>
		<artifactId>user-data</artifactId>
		<version>3.11.0</version>
	</parent>
...
```
to:
```
...
	<parent>
		<groupId>de.alpharogroup</groupId>
		<artifactId>user-data</artifactId>
		<version>3.12.0-SNAPSHOT</version>
	</parent>
...
```
If the versions are changed to the new snapshot version you can deploy it with maven.

This is it. Now we can develop on the new snapshot version. 


P.S.:You are right, this can be automated with a shell-script. You are welcome to provide one with a pull request :-)