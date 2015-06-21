## Creating a Sancho JAR

1. In Eclipse right-click the package node in package explorer for Sancho (`org.ggp.base.player.gamer.statemachine.sancho`) and select 'Export...'.
2. In the wizard that results select Java\Runnable JAR file on the first page.
3. In the next page select launch configuration 'Player - GGP Base', with the first library handling option (Extract required libraries into generated JAR), and exporting to 'Sancho.jar', then hit Finish.

## Running from a JAR

### Windows

`<to follow>`

### Linux

`while :; do java -XX:+UseG1GC -Xmx3g -d64 -jar Sancho.jar 9147 Sancho; done`
