## Gradle: Could not initialize class...
[Error Example](https://media.discordapp.net/attachments/965284036333424722/965743823445696552/11.png)

**Solution**:
Gradle is using the wrong version of Java/the JDK. 

Specify the correct version using:
`set %JAVA_HOME%=C:\Program Files\Java\jdk1.8.0_202`