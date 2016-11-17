## download & unzip(excludes files / folders)
```xml
<project>
    <target name="getTool">
        <get src="http://dev/tool.zip" dest="tool.zip" verbose="true" usetimestamp="true"/>

		<unzip src="tool.zip" dest="./">
			<mapper type="identity" />
				<patternset>
					<exclude name="filename"/>
					<exclude name="folder/"/>
				</patternset>
		</unzip>
    </target>
</project>
```