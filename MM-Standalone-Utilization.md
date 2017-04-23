From Command Line:

Run the JAR file with the dependencies as so: 

*java -jar MuShroomMapper-jar-with-dependencies.jar -l {lfr filename}.v -u {ucf filename}.json*

This method will output a .uf file for Fluigi Place and Route

From IDE ([Netbeans](https://netbeans.org/downloads/) preferred):

1.) Clone MM

2.) Build MM

3.) Place your LFR, UCF, and Fluigi .ini file as "lfr.v", "ucf.json", and "fluigi.ini", respectively in the cloned "MuShroomMapper/muShroomMapper/" directory, which also contains pom.xml.

4.) Run MM using DebugMain.java (not Main.java) as the main class.

This method will output a .uf file, as well as run Fluigi Place and Route with this file and the .ini specified, and output to MuShroomMapper/muShroomMapper/output/