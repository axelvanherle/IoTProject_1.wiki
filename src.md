# [randValToCClient.c](https://github.com/axelvanherle/IoTProject_1/blob/main/src/client/randValToCClient.c)

This program implements a procedure for transmitting a random value via the User Datagram Protocol (UDP). The program is executed for a predefined duration and generates a packet at regular intervals. Detailed explanations of the various components of the code are provided in the form of inline comments.

# [receiveValServer.c](https://github.com/axelvanherle/IoTProject_1/blob/main/src/server/receiveValServer.c)

This software initiates two threads. One thread listens for incoming packets and upon receiving two values, it sends the average of these values to the other thread for further processing. Detailed explanations of the various components of the code are provided in the form of inline comments.

# Dockerfiles

These are used in combination with the github actions.

#### [Dockerfile for the server](https://github.com/axelvanherle/IoTProject_1/blob/main/src/server/Dockerfile)
#### [Dockerfile for the client](https://github.com/axelvanherle/IoTProject_1/blob/main/src/client/Dockerfile)