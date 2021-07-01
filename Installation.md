### Plugin as dependency

##- Maven

`<repositories>`
    `<repository>`
        `<id>fren_gor</id>`
        `<url>https://nexus.frengor.com/repository/public/</url>`
    `</repository>`
`</repositories>`

`<dependency>`
    `<groupId>com.frengor</groupId>`
    `<artifactId>ultimateadvancementapi</artifactId>`
    `<version>1.0-SNAPSHOT</version>`
    `<scope>provided</scope>`
`</dependency>`

##- Gradle

...

## - or add plugin direct dependency (like eclipse)

Plugin version: just drop the jar in your plugins folder

Shadeable version: 

		<plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-shade-plugin</artifactId>
                    <version>3.1.0</version>
                    <configuration>
                        <createDependencyReducedPom>false</createDependencyReducedPom>
                        <minimizeJar>false</minimizeJar>
                        <relocations>
                            <relocation>
                                <pattern>com.fren_gor.ultimateAdvancementAPI</pattern>
                                <shadedPattern>*your path*.libs.com.fren_gor.ultimateAdvancementAPI
                                </shadedPattern>
                            </relocation>
                        </relocations>
                    </configuration>
                    <executions>
                        <execution>
                            <phase>package</phase>
                            <goals>
                                <goal>shade</goal>
                            </goals>
                        </execution>
                    </executions>
                </plugin>
		<plugins>
		
		
		
Your MainClass might be similar:

public class MainClass extends JavaPlugin {

    private AdvancementMain main;

    @Override
    public void onLoad() {

        main = new AdvancementMain(this);
        main.load();
      
    }

    @Override
    public void onEnable() {
	  /*database configuration goes here*/
    }

    @Override
    public void onDisable() {
        main.disable();
        main = null;
    }

}
