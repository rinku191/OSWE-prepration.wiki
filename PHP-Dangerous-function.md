<---------Command Exection----------->
* exec           - Returns last line of commands output
* passthru       - Passes commands output directly to the browser
* system         - Passes commands output directly to the browser and returns last line
shell_exec     - Returns commands output
* `` (backticks) - Same as shell_exec() but work in linux
* popen          - Opens read or write pipe to process of a command
* proc_open      - Similar to popen() but greater degree of control
* pcntl_exec     - Executes a program

<----------Code Execution------------------>
* eval()
* assert()  - identical to eval()
* preg_replace('/.*/e',...) - /e does an eval() on the match
* create_function()

<-----------LFI & RFI---------------------->
* include()
* include_once()
* require()
* require_once()

<------------Serialize & Deserialize-------->
* serialize()
* unserialize()

<---------- Info functio------------------->
* phpinfo()