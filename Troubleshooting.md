## Installation raises error "Could not find a version that satisfies the requirement..."

* Symptoms  
pip install cmd failed with error:   
"No matching distribution found for vapi-client-bindings==1.x.0 (from -r requirements.txt..."

* Cause   
File path was incorrect.

* Resolution   
Pass absolute [file URI scheme](https://en.wikipedia.org/wiki/File_URI_scheme) to the sdk lib folder. for e.g:   
For Mac:   
`pip install --upgrade --force-reinstall -r requirements.txt --extra-index-url file:///Users/strefethen/github/vsphere-automation-sdk-python/lib`   
For Windows:   
`pip install --upgrade --force-reinstall -r requirements.txt --extra-index-url file:\\\C:\Users\strefethen\github\vsphere-automation-sdk-python\lib`

## API invocation failed with error "com.vmware.vapi.std.errors_client.OperationNotFound..."

* Symptoms  
API call failed with exception:
"com.vmware.vapi.std.errors_client.OperationNotFound:   
{messages : [LocalizableMessage(id='vapi.method.input.invalid.interface',    
default_message="Cannot find service 'X.X.X.X'.", args=['X.X.X.X'])], data : None}"

* Cause   
vCenter version is too old and doesn't support the API yet. 

* Resolution   
Only work with APIs that are supported by your vCenter. You can find the supported vCenter versions in the latest [On-Prem vCenter Python API doc](https://github.com/vmware/vsphere-automation-sdk-python#vsphere-api-documentation). For [vcenter_client module](https://vmware.github.io/vsphere-automation-sdk-python/vsphere/6.7.1/com.vmware.html#module-com.vmware.vcenter_client), you can see the API reference stated that "The module is available starting in vSphere 6.5.".    
You can also find out what are the supported vSphere versions of each SDK sample in the general comment section. Such as: https://github.com/vmware/vsphere-automation-sdk-python/blob/master/samples/vsphere/vcenter/vm/list_vms.py#L18

## Certificate verification failed when making API calls

* Symptoms  
Making API calls raise following exception:      
`   
...   
RecursionError: maximum recursion depth exceeded while calling a Python object`   
...   
`OpenSSL.SSL.Error: [('SSL routines', 'tls_process_server_certificate', 'certificate verify failed')]`   
...   
`ssl.SSLError: ("bad handshake: Error([('SSL routines', 'tls_process_server_certificate', 'certificate verify failed')],)",)`   

* Cause   
vCenter server doesn't have a valid certificate configured.

* Resolution   
You can skip the certificate verification on the client side.   
If you run python sdk samples, you can pass "--skipverification" cmd parameter.   
If you making API calls in python cli, you can disable cert verification on the session object:   
`session = requests.session()`   
`session.verify = False `

## Unable to authenticate to API endpoint with correct credentials

* Symptoms   
Login using correct username/password failed with exception:   
`com.vmware.vapi.std.errors_client.Unauthenticated:   `
 `{messages : [LocalizableMessage(   `
   `id='com.vmware.vapi.endpoint.method.authentication.required',   `
   `default_message='Authentication required.', args=[])], data : None`

* Cause   
Used double quote for cmd parameters and didn't escape special chars in bash CLI. See [Bash manual](http://www.gnu.org/software/bash/manual/html_node/Double-Quotes.html) 

* Resolution   
Use single quote for cmd parameter values. Or escape special chars such as "$" when using double quote. 