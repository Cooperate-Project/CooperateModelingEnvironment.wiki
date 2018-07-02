This is a collection of common errors that might occur including possible solutions.

## I cannot save the editor content

Check if error log contains `org.eclipse.net4j.signal.RemoteException: java.lang.IllegalArgumentException: timeStamp (*) > current time (*)`. If so, ensure that the clock of the machine running the CDO repository and the machine running the CDO modeling environment are synchronized.
