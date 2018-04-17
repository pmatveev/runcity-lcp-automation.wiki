1. В \Tomcat\conf\context.xml добавить
`
	<Manager pathname="">
		<saveOnRestart>false</saveOnRestart>
	</Manager> 
`
2. В \Tomcat\conf\web.xml поднять длину сессии (в минутах)
`
    <session-config>
        <session-timeout>300</session-timeout>
    </session-config>
`