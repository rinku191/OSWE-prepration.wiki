<--------Acquire User supplied data------>
* $_GET and $HTTP_GET_VARS //parameter submitted in query string Ex: $_GET['username']
* $_POST and $HTTP_POST_VARS //parameter submitted in request body string Ex: $_POST['username']
* $_COOKIE and $HTTP_COOKIE_VARS //cookies submitted in the request Ex: $_COOKIE['name']
* $_REQUEST //contains all item the item in $_GET, $_POST and $_COOKIE
* $_FILES and $HTTP_POST_FILES //contains file uploaded in the request
* $_SERVER['PHP_SELF'] //contains current executing page
* $_SESSION //store session value Ex: $_SESSION['username'] = $_POST['username']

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