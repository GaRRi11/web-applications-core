## SPRING BOOT

In a Java Spring application, the main() method does not stop immediately after finishing its code like in C. This is because SpringApplication.run(MyApp.class, args) starts other threads, such as Tomcat server threads and background tasks, and blocks the main thread by waiting for the Spring Application context to close. This keeps the main thread alive, and as long as non-daemon threads are running, the JVM process does not exit.
