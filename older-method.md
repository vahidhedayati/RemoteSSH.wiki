```groovy
    import ssh.RemoteSSH

    class TestController {

	def sshConfig

       	def index() {
          int port=22

          RemoteSSH ash=new RemoteSSH('10.10.10.1', 'myuser', '', 'uname -a','',port)
          def result=ash.Result(sshConfig)


          RemoteSSH ash=new RemoteSSH('localhost', 'username', 'password','', 'uptime','',port)
          result=ash.Result(sshConfig)
          render(view: "index", model: [ak: result])
       }
    }
```

## Test/index.gsp:
    RemoteSSH result as follows:<br> ${ak}





## RemoteSSH construct, fields explained:
```groovy
           RemoteSSH ash=new RemoteSSH('hostname_to_connect_to','username_to_user_optional', 
           				'password_for_defined_user_optional','sudo_optional', 
	   				'command to run','filter_for_optional',port)
```

	   	The above is the full construct and options
	   	optional means empty '' fields can be provided
	   	in the case of sudo_optional change this to 'sudo' and it will exec command as sudo, 
	   	so long as user can sudo without passwords etc on remote host




## How to run it from a service 

# 1. Dependency injection with examples for RemoteSSH (groovy) and RemoteSSH (Java)

1.1 Service for Java Construct call :

This will send a command through connect to given ip and username. Passsword is blank and so is sudo and lastly filter
```groovy

	package test1

	import grails.plugin.remotessh.SshConfig


	class ConnectService {

   		def grailsApplication
   		def sshConfig
   	
   		def getResult(String command) {	  
	   		RemoteSSH rsh=new RemoteSSH('XX.XX.XX.XX', 'myuser','', '', command,'',0)
	   		def g= rsh.Result(sshConfig)
	   		return g
   		}

	}
```


1.2 Service for Groovy call of RemoteSSH

```groovy
	package test1

	import grails.plugin.remotessh.RemoteSSH


	class ConnectService {

   		def grailsApplication
   		def sshConfig
   		
   		def getResult(String command) {	  
	
	   		RemoteSSH rsh=new RemoteSSH()
	   		rsh.setHost('XX.XX.XX.XX')
	   		rsh.setPort(0)
	   		rsh.setUser('myuser')
	   		rsh.setUsercommand('whoami')
	   		def g=rsh.Result(sshConfig)
	   		return g
   		}

	}

```




1.2 Taglib
```groovy
         package test1
         class ConnectTagLib {
         static namespace = "connectit"
         def connectService
         def getResult=  { attrs, body ->
         	def command= attrs.remove('command')?.toString()
         	if(command) {
         		def result = connectService.getResult(command)
         		out << "${result}"
         	}
         }	
        }

```

1.3 GSP:
```gsp
      <connectit:getResult command="ls -l" />
```     
1.5 Controller:

```groovy
	def get1= {
		render (view : 'index1', model : [:]) 
	}
```


