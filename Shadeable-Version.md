UltimateAdvancementAPI comes with a shadeable version. Thus, you can import it with your project classes and not install it as a plugin. However, this is not always the best solution. **You may use the shadeable version when**:  
* _You know which server version your plugin will be run on._ UltimateAdvancementAPI uses NMS code, so it is preferable to use the plugin version when dealing with multiple versions.
* _You don't need the commands present in the plugin version._ Commands are not bounded in the shadeable version.
* _Other plugins don't need to use UltimateAdvancementAPI as well._ It is preferable to use the plugin version if multiple plugins will need the API. It is useless to have the same code repeated over and over.
* _Dependencies to your plugin will not need to use the shaded API._ Since the API will be shaded, the packages will become unclear due to relocation and someone could use the not-relocated ones instead. So it is prefereable to use the plugin version in this cases for cleareness.

```xml
        <!-- UltimateAdvancementAPI -->
        <dependency>
            <groupId>com.frengor</groupId>
            <artifactId>ultimateadvancementapi-shadeable</artifactId>
            <version>1.0-SNAPSHOT</version>
            <scope>compile</scope>
        </dependency>
```
```xml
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
                            <shadedPattern>
                                *your package*.libs.com.fren_gor.ultimateAdvancementAPI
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
```